<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>High-End Weather App</title>
    <!-- Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">
    <style>
        body {
            margin: 0;
            font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
            background-color: #000;
            color: #fff;
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            flex-direction: column;
            background: linear-gradient(180deg, #000000, #0a0a0a, #1a1a1a);
        }

        h1 {
            font-size: 2.5rem;
            margin-bottom: 20px;
            color: #00d4ff;
            text-shadow: 0 0 15px #00d4ff;
        }

        .search-container {
            display: flex;
            gap: 10px;
            margin-bottom: 20px;
        }

        .search-container input {
            padding: 12px;
            font-size: 16px;
            border: none;
            border-radius: 8px;
            outline: none;
            width: 250px;
            background: #111;
            color: #fff;
            box-shadow: inset 0 0 5px #00d4ff;
        }

        .btn {
            padding: 12px 16px;
            font-size: 16px;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            background: #00d4ff;
            color: #000;
            transition: all 0.3s ease;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 0 10px #00d4ff;
        }

        .btn:hover {
            background: #00a3cc;
            box-shadow: 0 0 20px #00f0ff;
        }

        #weather-info {
            background: rgba(255, 255, 255, 0.05);
            padding: 20px;
            border-radius: 12px;
            text-align: center;
            box-shadow: 0 0 15px rgba(0, 212, 255, 0.5);
            max-width: 400px;
            width: 100%;
        }

        #weather-info h2 {
            margin: 10px 0;
            font-size: 1.8rem;
        }

        #weather-info p {
            margin: 6px 0;
            font-size: 1.1rem;
        }

        .storm-alert {
            margin-top: 15px;
            padding: 12px;
            border-radius: 8px;
            background: rgba(255, 0, 0, 0.2);
            color: #ff4d4d;
            font-weight: bold;
            box-shadow: 0 0 10px #ff0000;
        }
    </style>
</head>

<body>
    <h1>Weather App</h1>

    <!-- Search -->
    <div class="search-container">
        <input type="text" id="city" placeholder="Enter city name" required>
        <button id="search-btn" class="btn"><i class="fas fa-search"></i></button>
        <button id="storm-btn" class="btn" style="background:#ff4d4d; color:#fff; box-shadow:0 0 10px #ff4d4d;">
            <i class="fas fa-bolt"></i>
        </button>
    </div>

    <!-- Weather Info -->
    <div id="weather-info">Search for a city to see weather data...</div>

    <script>
        const apiKey = "8f606f49304ee7b82c037be6f93ea253";
        const weatherInfo = document.getElementById("weather-info");

        // Search weather
        document.getElementById("search-btn").addEventListener("click", () => {
            const city = document.getElementById("city").value.trim();
            if (city) {
                fetchWeather(city);
            }
        });

        // Storm Alert button
        document.getElementById("storm-btn").addEventListener("click", async () => {
            const city = document.getElementById("city").value.trim();
            if (city) {
                weatherInfo.innerHTML = "<p>Checking for storms...</p>";
                await fetchWeather(city, true);
            }
        });

        // Fetch Weather
        async function fetchWeather(city, stormCheck = false) {
            weatherInfo.innerHTML = "<p>Loading...</p>";
            try {
                const response = await fetch(
                    `https://api.openweathermap.org/data/2.5/weather?q=${city}&units=metric&appid=${apiKey}`
                );
                if (!response.ok) {
                    throw new Error("City not found");
                }
                const data = await response.json();

                const weatherDesc = data.weather[0].description.toLowerCase();
                const stormKeywords = ["storm", "thunderstorm", "tornado", "hurricane", "cyclone", "hail"];
                const isStorm = stormKeywords.some(keyword => weatherDesc.includes(keyword));

                let html = `
          <h2>${data.name}, ${data.sys.country}</h2>
          <p><i class="fas fa-temperature-high"></i> Temperature: ${data.main.temp}°C</p>
          <p><i class="fas fa-cloud"></i> Weather: ${data.weather[0].description}</p>
          <p><i class="fas fa-tint"></i> Humidity: ${data.main.humidity}%</p>
          <p><i class="fas fa-wind"></i> Wind Speed: ${data.wind.speed} m/s</p>
        `;

                if (stormCheck && isStorm) {
                    html += `<div class="storm-alert"><i class="fas fa-bolt"></i> STORM ALERT! Severe weather detected.</div>`;
                } else if (stormCheck && !isStorm) {
                    html += `<div class="storm-alert" style="background:rgba(0,255,0,0.2); color:#00ff00; box-shadow:0 0 10px #00ff00;">
            <i class="fas fa-check-circle"></i> No storms detected.
          </div>`;
                }

                weatherInfo.innerHTML = html;
            } catch (error) {
                weatherInfo.innerHTML = `<p style="color:red;">Error: ${error.message}</p>`;
            }
        }
    </script>
</body>

</html>
