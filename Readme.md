# SpecFlow, RestSharp, and LivingDoc API Tests

This project contains API test scenarios written with SpecFlow and RestSharp, using NUnit as the test framework. SpecFlow Plus LivingDoc generates an HTML report from the test results.

The scenarios exercise the public JSONPlaceholder API at `https://jsonplaceholder.typicode.com/`.

## Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- SpecFlow Plus LivingDoc CLI:

  ```bash
  dotnet tool install --global SpecFlow.Plus.LivingDoc.CLI
  ```

- Internet access for the JSONPlaceholder API

## Running the Tests

Run the following commands from the project directory:

```bash
dotnet build
dotnet test
./generate_report.sh
```

## Viewing the Report

Open `logs/LivingDoc.html` in a web browser to view the test report.
