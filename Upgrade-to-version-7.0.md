# New Architecture
Enterprise Library Data Access Application Block version 7.0 was restructured compared to version 6.3, in order to improve support for specific databases. The major difference is that while previously it was composed of one NuGet package that supported all databases, in version 7.0 the package was split to one common package, `EnterpriseLibrary.Data.NetCore` (The same package as in version 6.3), and then a series of dependent packages, one for each database technology. This new structure prevents adding dependencies on packages you never really need, reducing dependency hell and package footprint.

DAAB 7.0 is composed of the following packages:
|Package name                            |Supports database | Supports platform
|----------------------------------------|------------------|----------------
|EnterpriseLibrary.Data.NetCore          |Any database not directly supported by other packages, through `GenericDatabase`| .NET Standard 2.0, .NET Core 2.1, .NET Core 3.1, 4.5.2, 4.6, 4.7
|EnterpriseLibrary.Data.SqlServer.NetCore|SQL Server        |.NET Standard 2.0, .NET Core 2.1, 3.1, .NET Framework 4.5.2, 4.6, 4.7
|EnterpriseLibrary.Data.Oracle.NetCore   |Oracle            |.NET Standard 2.0, .NET Core 2.1, 3.1, .NET Framework 4.5.2, 4.6, 4.7
|EnterpriseLibrary.Data.OleDb.NetCore    |OLE DB providers  |.NET Standard 2.0, .NET Core 2.1, 3.1, .NET Framework 4.5.2, 4.6, 4.7
|EnterpriseLibrary.Data.Odbc.NetCore     |ODBC providers    |.NET Standard 2.0, .NET Core 2.1, 3.1, .NET Framework 4.5.2, 4.6, 4.7
|EnterpriseLibrary.Data.SqlCe.NetCore    |SQL CE embedded db|.NET Framework 4.5.2, 4.6, 4.7
