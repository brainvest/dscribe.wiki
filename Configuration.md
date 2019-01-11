# User secrets
The server side has two entry applications, each uses its own user secrets/environment variables:

## Sample Auth Server

```json
{
  "ConnectionStrings": {
    "Auth_SqlServer": "Server=.;Database=AuthDatabaseName;Trusted_Connection=True;MultipleActiveResultSets=true;",
    "Auth_MySql": "server=localhost;database=authdatabasename;user=someuser;password=somepass"
  },
  "EfProvider": "SqlServer", //Or "MySql"
  "Clients": [
    {
      "ClientId": "dscribe",
      "ClientName": "dscribe",
      "RedirectUris": [ "http://localhost:4200/auth-callback" ],
      "PostLogoutRedirectUris": [ "http://localhost:4200/" ],
      "SilentRefreshUris": [ "http://localhost:4200/oidc-silent-refresh/index.html" ]
    }
  ],
  "Config": {
    "ApplicationName": "Sample Auth Server",
    "Organization": "Brainvest",
    "Description": "This is a sample auth server for <a href='https://github.com/brainvest/dscribe'>dscribe</a>",
    "AllowRegistration": true,
    "PathBase": ""
  }
}
```

## Host

```json
{
  "ConnectionStrings": {
    "Engine_SqlServer": "Server=.;Database=MetadataDatabaseName;Trusted_Connection=True;MultipleActiveResultSets=True;",
    "Engine_MySql": "server=localhost;database=metadatadatabasename;user=someuser;password=somepass",
    "DefaultLob": "Server=localhost;Database=lobdatabasename;Trusted_Connection=True;MultipleActiveResultSets=True;"
  },
  "EfProvider": "SqlServer",
  "GlobalConfiguration": {
    "ImplementationsDirectory": "c:\\dscribe\\code", //any path on server computer, should allow read/write to the user running server app
    "TempDirectory": "c:\\
***
dscribe\temp" //any path on server computer, should allow read/write to the user running server app
  }
}
```

# Client

The demo app has `environment.ts` and `environment.prod.ts`. These can be used to configure different server urls for your development and production environments.
