# Cirreum.Runtime.Messaging v3 → v4 Migration

v4 moves the package's extension methods out of the `Microsoft.AspNetCore.Hosting` namespace and
into `Cirreum.Runtime`. The package does not use ASP.NET Core, and an application that is not built
on the Web SDK had to import an ASP.NET Core namespace to call `AddMessaging()`. `Cirreum.Runtime` is the
namespace `DomainApplication` is declared in, so an application already imports it.

Nothing else changed: method names, parameters, behaviour and configuration are the same.

---

## Breaking change

| v3.x | v4.0 |
| --- | --- |
| `Microsoft.AspNetCore.Hosting.HostingExtensions` | `Cirreum.Runtime.HostingExtensions` |

This is a binary break: an assembly compiled against v3.x must be recompiled.

---

## Migration

1. Update the package reference to 4.0.0.
2. Rebuild.

An application that calls `AddMessaging()` from a file that imports `Cirreum.Runtime` needs no source
change. A file that reached the methods only through `using Microsoft.AspNetCore.Hosting;` or the
Web SDK's implicit usings, and does not import `Cirreum.Runtime`, adds:

```csharp
using Cirreum.Runtime;
```
