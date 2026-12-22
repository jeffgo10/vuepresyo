FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src

COPY VuePresyo.Api.csproj ./
RUN dotnet restore VuePresyo.Api.csproj

COPY . ./
RUN dotnet publish VuePresyo.Api.csproj -c Release -o /app/publish /p:UseAppHost=false

FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS runtime
WORKDIR /app

ENV URLS=http://+:8080 \
    ConnectionStrings__DefaultConnection="Data Source=/app/data/vuepresyo.db" \
    Storage__RootPath="/app/data/storage"

RUN mkdir -p /app/data/storage && chown -R app:app /app/data

COPY --from=build /app/publish ./

USER app
EXPOSE 8080

ENTRYPOINT ["dotnet", "VuePresyo.Api.dll"]
