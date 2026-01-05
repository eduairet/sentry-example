FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /app

COPY Sentry.slnx .
COPY SentryApi/SentryApi.csproj ./SentryApi/

RUN dotnet restore ./SentryApi/SentryApi.csproj

COPY . .
RUN dotnet publish ./SentryApi/SentryApi.csproj -c Release -o /app/publish

FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS runtime
WORKDIR /app
EXPOSE 80
COPY --from=build /app/publish .
ENTRYPOINT ["dotnet", "SentryApi.dll"]