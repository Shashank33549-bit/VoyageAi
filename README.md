# VoyageAI
AI-powered travel planning web application built with Java/JSP/Servlets.

## Required environment variables
- `GEMINI_API_KEY`
- `GEOAPIFY_API_KEY`
- `OPENWEATHER_API_KEY`
- `VOYAGE_DB_USER` (optional, defaults to `root`)
- `VOYAGE_DB_PASSWORD`

Never commit API keys or database passwords.

## Run
Import as an Eclipse Dynamic Web Project, configure Tomcat 10.1 and the required Java dependencies, create the `voyageai` MySQL database, set the environment variables, then run on Tomcat.
