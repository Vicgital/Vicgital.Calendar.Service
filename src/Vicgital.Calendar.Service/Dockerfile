FROM mcr.microsoft.com/dotnet/aspnet:11.0

ARG source=.
WORKDIR /app
EXPOSE 50051
COPY $source .
ENTRYPOINT ["dotnet", "Vicgital.Calendar.Service.dll"]