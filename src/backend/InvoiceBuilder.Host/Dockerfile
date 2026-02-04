FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS base
USER $APP_UID
WORKDIR /app
EXPOSE 8080
EXPOSE 8081

FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
ARG BUILD_CONFIGURATION=Release
WORKDIR /src
COPY ["Directory.Packages.props", "."]
COPY ["Directory.Build.props", "."]
COPY ["InvoiceBuilder.Host/InvoiceBuilder.Host.csproj", "InvoiceBuilder.Host/"]
COPY ["Common/Modules.Common.API/Modules.Common.API.csproj", "Common/Modules.Common.API/"]
COPY ["Common/Modules.Common.Domain/Modules.Common.Domain.csproj", "Common/Modules.Common.Domain/"]
COPY ["Common/Modules.Common.Application/Modules.Common.Application.csproj", "Common/Modules.Common.Application/"]
COPY ["Common/Modules.Common.Infrastructure/Modules.Common.Infrastructure.csproj", "Common/Modules.Common.Infrastructure/"]
COPY ["Users/Modules.Users.Features/Modules.Users.Features.csproj", "Users/Modules.Users.Features/"]
COPY ["Users/Modules.Users.Infrastructure/Modules.Users.Infrastructure.csproj", "Users/Modules.Users.Infrastructure/"]
COPY ["Users/Modules.Users.Domain/Modules.Users.Domain.csproj", "Users/Modules.Users.Domain/"]
RUN dotnet restore "InvoiceBuilder.Host/InvoiceBuilder.Host.csproj"
COPY . .
WORKDIR "/src/InvoiceBuilder.Host"
RUN dotnet build "./InvoiceBuilder.Host.csproj" -c $BUILD_CONFIGURATION -o /app/build

FROM build AS publish
ARG BUILD_CONFIGURATION=Release
RUN dotnet publish "./InvoiceBuilder.Host.csproj" -c $BUILD_CONFIGURATION -o /app/publish /p:UseAppHost=false

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "InvoiceBuilder.Host.dll"]
