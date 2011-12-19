## Background
In recent developments of the csipopt project, I have been able to remove the `unsafe` directive requirement. This has lead to a number of desirable side effects:

* csipopt can be executed within a Silverlight 5 application, provided the security level is elevated trust and the application runs in so-called out-of-browser mode. The native Ipopt DLL:s also need to be located in a folder specified in the `PATH` environment variable.
* It is considerably more convenient to access the native C interface methods directly from C#, circumventing the need for an `Ipopt` class wrapper. To facilitate this approach, I have moved all P/Invoke methods accessing the native Ipopt DLL to a separate static class `IpoptAdapter` and made the methods public.
* BREAKING CHANGE: The class wrapper `Ipopt` has been renamed to `IpoptProblem`. The public API is intact, but the class is no longer sealed, and it has been refactored to facilitate subclassing. With this modification, it is now possible to set up an optimization problem either by initializing the `IpoptProblem` base class and appoint the relevant callback functions, or by subclassing `IpoptProblem` and override dummy callback functions defined in the base class.

## Silverlight compatibility
The recently released Silverlight version 5 supports P/Invoke, and with the recent removal of the `unsafe` directive requirement in csipopt it has become possible to invoke Ipopt even from (elevated-trust, running out-of-browser) Silverlight code. However, to meet all requirements of Silverlight security, it has been necessary to add the `AllowReversePInvokeCalls` attribute to all methods that are to be called back from the native Ipopt code, i.e. function, constraint evaluation etc. An example of this can be seen in [this](https://github.com/cureos/csipopt/blob/master/nlp/RosenbrockPostOffice.cs) implementation.  
The same strict rules do not seem to apply to the regular .NET runtime. On the other hand, the .NET runtime has no problem with the addition of this attribute either. Therefore, to enable maximum portability, it is recommended that all callback function implementations are decorated with the `AllowReversePInvokeCalls` attribute.

## Example usage
###  Preferred approach: using subclassing
The improved `IpoptProblem` class is focused on facilitating sub-classing. The [HS071](https://github.com/cureos/csipopt/blob/master/nlp/HS071.cs) class in the code samples illustrates how this sub-classing can be managed:

1. The subclass constructor calls the protected base class constructor to define number of variables, constraints, bounds, etc. It is also possible to specify whether an exact Hessian or a Hessian approximation should be applied, and whether there should be a callback from the optimizer to an intermediate function after each iteration step for reporting and potentially manual intervention of the optimization.
2. The subclass overrides the following base class methods: `eval_f`, `eval_g`, `eval_grad_f`, `eval_jac_g` and (optionally) `eval_h`. The Hessian evaluation method `eval_h` need only be implemented if exact Hessian evaluation is requested.
3. If intermediate callback has been requested in the constructor, the base class method `intermediate` also has to be overridden by the subclass.

Access of the implemented sub-class is illustrated in [MainClass](https://github.com/cureos/csipopt/blob/master/Cureos.Numerics/hs071_cs/MainClass.cs) in the hs071_cs example in the VS 2010 solution. Simply instantiate the subclassed problem, configure it if required for example using the `AddOption` and `SetScaling` methods, and request the Ipopt engine to solve the problem by calling the `SolveProblem` method. To ensure that resources are cleaned up sufficiently, the class can be initialized inside a `using` statement.

### Invoking native methods directly
The basis for invoking Ipopt from C# (or any managed language) code has been the native C interface. The interface is relatively clean, and with the recent modifications of the native method and callback function signatures, it is relatively straightforward and safe to access the Ipopt C interface directly through the new `IpoptAdapter` class.

An example of this approach is given in the setting up and execution of the Rosenbrock Post Office example in the latter part of the `StartOptButton_Click` method in [this](https://github.com/cureos/csipopt/blob/master/Cureos.Numerics/hs071_sl/MainPage.xaml.cs) file.

1. First, call the `IpoptAdapter.CreateIpoptProblem` to define number of variables, constraints, etc., and to appoint the callback function implementations. The `CreateIpoptProblem` method will return a handle to the Ipopt problem.
2. If required, further configure the problem using e.g. `IpoptAdapter.AddIpoptStrOption`, `IpoptAdapter.AddIpoptNumOption`, `IpoptAdapter.SetIpoptProblemScaling`. The problem pointer is used as input to all these methods.
3. Request that the problem be solved by calling `IpoptAdapter.IpoptSolve`.

In the native callback functions, the last argument is designated for arbitrary user data and is primarily provided to match the signature of the C interface. I have not been able to identify a convenient approach for making use of this argument, and normally I simply pass the `IntPtr.Zero` parameter in this argument. If there is a need for state information in the optimization, the recommended approach is to subclass `IpoptProblem` and maintain the state information within the instantiated object.

### Using managed callback functions
For backwards compatibility, I have maintained the original approach where the Ipopt problem is set up using managed callback functions. There is a slight overhead using this approach, since the managed callback functions are called via native callback implementations. The delegates corresponding to these managed callback functions are now located in the _Public delegates_ section of the [IpoptProblem.cs](https://github.com/cureos/csipopt/blob/master/src/IpoptProblem.cs) file.

Examples where this approach is still used are given in the small example programs in various languages: [C#](https://github.com/cureos/csipopt/blob/master/nlp/Program.cs), [VB.NET](https://github.com/cureos/csipopt/blob/master/nlp/Program.vb) and [F#](https://github.com/cureos/csipopt/blob/master/nlp/Program.fs).

The base class `IpoptProblem` is instantiated using the managed callback function constructor. Once the problem has been instantiated, the usage is the same as in the subclassing approach. 

### Base class instantiation using native callback functions
I have also implemented an `IpoptProblem` constructor for native callback functions, see the _Constructors_ section of the [IpoptProblem.cs](https://github.com/cureos/csipopt/blob/master/src/IpoptProblem.cs) file. The usage approach is the same as when instantiating the `IpoptProblem` base class using managed callback functions. This approach should be marginally more efficient than when using managed function callbacks, since the managed function callbacks are in turn invoked via native implementations. On the other hand, the managed callback functions have slightly cleaner signatures.
