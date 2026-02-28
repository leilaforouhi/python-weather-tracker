def get_weather(city):
    # Simulated weather database
    data = {"Tehran": "Sunny, 22°C", "New York": "Cloudy, 10°C", "London": "Rainy, 8°C"}
    status = data.get(city, "City not found")
    print(f"Weather in {city}: {status}")

if __name__ == "__main__":
    cities = ["Tehran", "London"]
    for city in cities:
        get_weather(city)
    print("Weather update complete.")
