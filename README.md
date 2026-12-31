# Vidly

A movie rental app, built while following Mosh Hamedani's ASP.NET MVC 5 course.

- Manage customers, membership types and movies.
- Record rentals through a Web API that checks each movie is in stock.
- Only people with the right role are offered the page for adding movies.

Built with C#, ASP.NET MVC 5, Web API 2, Entity Framework 6, AutoMapper and ASP.NET Identity.

## Run it

You need Visual Studio with the ASP.NET workload and SQL Server, on Windows.

1. Open `Vidly.sln` and restore the NuGet packages.
2. In `Vidly/Web.config`, add a database name to `DefaultConnection`, for example `Initial Catalog=Vidly`.
3. In the Package Manager Console, run `Update-Database`.
4. Press F5.

The migrations add sample accounts. Remove them before using this anywhere public.
