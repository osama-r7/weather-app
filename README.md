# Weather API - ASP.NET Core Practice Project

A simple RESTful weather API built with ASP.NET Core for learning and practicing API development concepts.

## Features
- Get current weather by city name or coordinates
- Support for 20 major cities worldwide
- Mock weather data generation
- Clean architecture with dependency injection
- Swagger API documentation

## Endpoints
- `GET /api/weather/current?city={cityName}` - Get weather by city name
- `GET /api/weather/current?lat={lat}&lng={lng}` - Get weather by coordinates  
- `GET /api/weather/cities` - List all available cities

## Tech Stack
- ASP.NET Core Web API
- C# 
- Dependency Injection
- Static data (no database required)

## Purpose
This is a practice project focused on:
- REST API design principles
- Controller and service layer patterns
- Git workflow with feature branches
- API testing and documentation

Perfect for learning API development fundamentals!