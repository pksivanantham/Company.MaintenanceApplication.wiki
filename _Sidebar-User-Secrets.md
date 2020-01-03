1. Navigate to proj directory
2. Open poweshell 

3. Initialize the new user-secrets file

   ` dotnet user-secrets init`

4. Add the secrets to the file

    `dotnet user-secrets set "key" "value"`

5.List the secrets

     `dotnet user-secrets list`

6.View the JSON file in directory
 `%APPDATA%\Microsoft\UserSecrets\<user_secrets_id>\secrets.json`

REF:[Safe storage of app secrets in development in ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/security/app-secrets?view=aspnetcore-3.1&tabs=windows)



