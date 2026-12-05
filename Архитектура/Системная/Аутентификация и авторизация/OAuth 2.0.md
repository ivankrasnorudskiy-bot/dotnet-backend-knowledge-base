# OAuth 2.0

[[OpenID Connect]]
OAuth 2.0 — это протокол авторизации, который позволяет сторонним приложениям получить ограниченный доступ к ресурсам без необходимости предоставления логина и пароля. Пользователь может авторизовать приложения через специальную страницу (например, для аутентификации через Google или Facebook), при этом предоставляя доступ к своей информации только для определенного уровня.

OAuth 2.0 поддерживает несколько потоков авторизации, адаптированных к различным типам приложений, таким как веб-приложения, мобильные приложения и серверные приложения. Протокол также вводит понятие токенов доступа и обновления, что позволяет долгое время поддерживать доступ без необходимости повторной аутентификации.

Использование OAuth 2.0 в приложении на ASP.NET Core позволяет интегрировать авторизацию через внешние сервисы, такие как Google, Facebook, GitHub и другие. Процесс настройки OAuth 2.0 в ASP.NET Core включает несколько основных этапов. Я постараюсь охватить каждый шаг подробно.

Основные компоненты OAuth 2.0 включают:

1. **Ресурсный сервер**: сервер, который защищает ресурсы пользователя.
2. **Клиент**: приложение, которое запрашивает доступ к ресурсам пользователя.
3. **Пользователь (или ресурсный владелец)**: владелец ресурсов, который дает разрешение на доступ к своим данным.
4. **Авторизационный сервер**: сервер, который обрабатывает запросы на авторизацию и выдачу токенов доступа.

## 1. Установка необходимых пакетов

Вам понадобятся пакеты, которые позволяют использовать OAuth. Для этого добавьте в ваш проект следующие NuGet-пакеты:

```bash
dotnet add package Microsoft.AspNetCore.Authentication.OAuth
dotnet add package Microsoft.AspNetCore.Authentication.Google
```

Если вы хотите использовать другие провайдеры, такие как Facebook или GitHub, установите соответствующие пакеты.

## 2. Регистрация приложения на провайдере OAuth

Для использования OAuth с любым внешним провайдером вам нужно зарегистрировать ваше приложение на их сайте, чтобы получить **Client ID** и **Client Secret**. Например, если вы хотите использовать Google, вам необходимо:

- Перейти в [https://console.developers.google.com/](https://console.developers.google.com/ "https://console.developers.google.com/").
- Создать новый проект.
- Перейти в раздел "Credentials" и создать учетные данные OAuth 2.0, выбрав тип "Web application".
- Укажите URI перенаправления (например, `https://localhost:5001/signin-google`).

## 3. Конфигурация сервиса аутентификации

В основном классе вашего приложения (`Startup.cs` или `Program.cs`, в зависимости от версии .NET Core) добавьте конфигурацию для аутентификации с использованием OAuth 2.0. Пример для Google:

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddAuthentication(options =>
    {
        options.DefaultScheme = CookieAuthenticationDefaults.AuthenticationScheme;
        options.DefaultChallengeScheme = GoogleDefaults.AuthenticationScheme;
    })
    .AddCookie()
    .AddGoogle(googleOptions =>
    {
        googleOptions.ClientId = Configuration["Authentication:Google:ClientId"];
        googleOptions.ClientSecret = Configuration["Authentication:Google:ClientSecret"];
        googleOptions.Scope.Add("email");
        googleOptions.Scope.Add("profile");
        googleOptions.SaveTokens = true; // сохраняем токены
        googleOptions.AccessDeniedPath = "/Home/AccessDenied"; // URL для доступа после отказа
    });

    services.AddControllersWithViews();
}
```

Не забудьте добавить `using Microsoft.AspNetCore.Authentication;` и `using Microsoft.AspNetCore.Authentication.Google;`.

## 4. Настройка конфигурации

Добавьте параметры аутентификации в файл конфигурации `appsettings.json`:

```json
{
  "Authentication": {
    "Google": {
      "ClientId": "ваш_client_id",
      "ClientSecret": "ваш_client_secret"
    }
  }
}
```

## 5. Настройка маршрутов

В методе `Configure` вашего класса `Startup` добавьте middleware для аутентификации до маршрутизации:

```csharp
public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
{
    if (env.IsDevelopment())
    {
        app.UseDeveloperExceptionPage();
    }
    else
    {
        app.UseExceptionHandler("/Home/Error");
        app.UseHsts();
    }

    app.UseHttpsRedirection();
    app.UseStaticFiles();
    app.UseRouting();

    app.UseAuthentication(); // Добавляем аутентификацию
    app.UseAuthorization();

    app.UseEndpoints(endpoints =>
    {
        endpoints.MapControllerRoute(
            name: "default",
            pattern: "{controller=Home}/{action=Index}/{id?}");
    });
}
```

## 6. Создание контроллера для аутентификации

Создайте контроллер, который будет обрабатывать вход и выход пользователей. Например:

```csharp
public class AccountController : Controller
{
    [HttpGet]
    public IActionResult Login(string returnUrl = "/")
    {
        var redirectUrl = Url.Action("LoginCallback", "Account", new { returnUrl });
        var properties = new AuthenticationProperties { RedirectUri = redirectUrl };
        return Challenge(properties, GoogleDefaults.AuthenticationScheme);
    }

    [HttpGet]
    public async Task<IActionResult> LoginCallback(string returnUrl = "/")
    {
        var result = await HttpContext.AuthenticateAsync(CookieAuthenticationDefaults.AuthenticationScheme);
        if (result.Succeeded)
        {
            // Здесь вы можете получить информацию о пользователе
            var name = result.Principal.FindFirst(ClaimTypes.Name)?.Value;
            var email = result.Principal.FindFirst(ClaimTypes.Email)?.Value;

            // Здесь добавить логику для работы с данными пользователя
        }

        return LocalRedirect(returnUrl);
    }

    [HttpPost]
    [ValidateAntiForgeryToken]
    public async Task<IActionResult> Logout()
    {
        await HttpContext.SignOutAsync(CookieAuthenticationDefaults.AuthenticationScheme);
        return RedirectToAction("Index", "Home");
    }
}
```

## 7. Настройка маршрутов

Не забудьте добавить маршруты в вашем `Startup.cs`, чтобы контроллер мог обрабатывать запросы:

```csharp
endpoints.MapControllerRoute(
    name: "account",
    pattern: "account/{action=Login}/{returnUrl?}",
    defaults: new { controller = "Account" });
```

## 8. Создание представлений

Создайте соответствующие представления (views), такие как страницу входа и домашнюю страницу, где вы будете выводить информацию о пользователе после успешной авторизации.

## Заключение

С помощью приведённых шагов вы настраиваете OAuth 2.0 в вашем приложении на ASP.NET Core. Это позволяет пользователям входить в ваше приложение, используя свои учетные записи в сторонних сервисах. Не забудьте протестировать функциональность, чтобы убедиться, что всё работает корректно, и учитывайте безопасность при развертывании в продакшен.

ПродолжайЕщё
