# Umbraco Headless Backend

This project contains the Umbraco CMS installation that powers my headless setup. The CMS is responsible for managing all content, media, document types, and publishing workflows. It exposes the content through the Umbraco Delivery API, which is later consumed by my Node API and React frontend.

## About This Project

This instance of Umbraco runs locally during development. It is configured with two document types, Home Page and Project. Each document type contains structured fields such as title, description, technologies, body text, and images.

The Delivery API returns this data as JSON, which makes it easy for external applications to fetch content without using Umbraco templates or Razor views.

## How To Run Locally

1. Make sure you have the latest .NET SDK installed.
2. Open the project folder in your terminal.
3. Run the CMS with:
   `dotnet run`
4. Once it starts, you can visit the back office at:
   `https://localhost:xxxx/umbraco`
   The exact port will come from launchSettings.json.
5. Create your content, publish it, and the API endpoint will be available at:
   `https://localhost:xxxx/umbraco/delivery/api/v2/content`

## What This CMS Powers

This backend is the source of truth for:

- Home Page content
- Project detail pages
- Media items
- Routing information

My Node API consumes this content and prepares a clean JSON structure for the React frontend.

## Version Info

- .NET 9
- Umbraco 16
