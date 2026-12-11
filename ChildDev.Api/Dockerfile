FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY ChildDev.Api.csproj .
RUN dotnet restore
COPY . .
RUN dotnet publish -c Release -o /app/publish

# levelUp #83: pinned to 8.0.34 by digest (KEV CVE-2026-111497 and two Kestrel request-smuggling CVEs are fixed in
# 8.0.34). A floating "8.0" tag let a cached 8.0.27 image ship again on rebuild. .NET 8 is end of life; the .NET 10
# port is the real fix. Bump tag and digest together.
FROM mcr.microsoft.com/dotnet/aspnet:8.0.34@sha256:dccacae9e0e103b5d3ba5fbe442dd8d3316b990cd8f2ec9be0a0ec9db0c0e520 AS runtime
WORKDIR /app
COPY --from=build /app/publish .
RUN mkdir -p /app/wwwroot/downloads
EXPOSE 8080
ENV ASPNETCORE_URLS=http://+:8080
ENTRYPOINT ["dotnet", "ChildDev.Api.dll"]
