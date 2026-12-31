# InstanceValidator

A small Windows tool from October 2021 that shows the instance numbers from config files and from a database side by side.

A product that runs as several services writes its number in both places. When they differ you see it at once, without opening each file. There are no tests, so treat it as an example.

## ✨ Technologies

- `C#`
- `WinForms`
- `.NET Framework 4.7.2`
- `SQL database`

## 🚀 Features

- Compares each service's config file with the database
- Changes the number in the files
- Reads the database password from the environment, never from the code

## 📍 The Process

I wrote it in 2021. For publishing it, the names of the product and its tables were replaced by neutral ones, so it needs small changes before it fits a real system.

## 🚦 Running the Project

Open `InstanceValidator.sln` in Visual Studio. Set `INSTANCE_DB_PASSWORD` in your environment before you start it.
