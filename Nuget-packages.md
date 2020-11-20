# 1. Entity Framework Core
* Microsoft.EntityFrameworkCore
* Microsoft.EntityFrameworkCore.SqlServer
* Microsoft.EntityFrameworkCore.Tools

## 2. Enable Razor Runtime
### 2.1 Install Package
```
Microsoft.AspNetCore.Mvc.Razor.RuntimeCompilation
```
### 2.2 Update ConfigureServices() method
Update the project's Startup.ConfigureServices method to include a call to **AddRazorRuntimeCompilation()**.
```
        public void ConfigureServices(IServiceCollection services)
        {
            services.AddControllersWithViews().AddRazorRuntimeCompilation();
        }
```

Ref on [MS Document](https://docs.microsoft.com/en-us/aspnet/core/mvc/views/view-compilation?view=aspnetcore-3.1&tabs=visual-studio)

# 3. AutoMapper