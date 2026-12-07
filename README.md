# How to Convert Excel to PDF in Blazor WebAssembly Without a Server

TXSheetControl.Blazor.ExcelToPdf demonstrates this workflow using TX Sheet Control 2.0.0. All business data is synthetic.

[Read the tutorial](https://www.textcontrol.com/blog/2026/12/05/how-to-convert-excel-to-pdf-in-blazor-webassembly-without-a-server/).

## Run the sample

1. Use Visual Studio 2026 or the .NET 10 SDK. Open `TXSheetControl.Blazor.ExcelToPdf.slnx` or use the commands below.
2. Register the `nuget` folder from your licensed TX Sheet Control 2.0.0 download as a NuGet package source, then run `dotnet restore TXSheetControl.Blazor.ExcelToPdf.slnx`.
3. Copy your browser license to `TXSheetControl.Blazor.ExcelToPdf/wwwroot/tx-sheet-control-license.txt`.
4. Run `dotnet run --project TXSheetControl.Blazor.ExcelToPdf/TXSheetControl.Blazor.ExcelToPdf.csproj` and open the URL printed by the host.

## Example files

The `output` folder contains the generated workbook or PDF files for this example.

Product binaries, license files, dependency folders, database files, and build output are excluded. The local host delivers application assets; spreadsheet editing runs in the browser. Server-side parsing or persistence is included only in the examples that demonstrate those tasks.
