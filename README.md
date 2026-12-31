# InstanceValidator

A small Windows tool from October 2021. A product that runs as several services writes the number of its instance in two places: in each service's config file, and in a database. The tool shows both next to each other, so you see when they differ, and can change the number in the files.

It's a WinForms program in C# on .NET Framework 4.7.2. Open `InstanceValidator.sln` in Visual Studio.

Set `INSTANCE_DB_PASSWORD` in your environment before you start it. The password is never stored in the code.

The names of the product and its tables are replaced by neutral ones, so it needs small changes before it fits a real system. There are no tests.
