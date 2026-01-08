// Import necessary DOM elements
const container = document.querySelector('.container');
const search = document.querySelector('.search-box button');
const weatherBox = document.querySelector('.weather-box');
const weatherDetails = document.querySelector('.weather-details');
const error404 = document.querySelector('.not-found');

// Add event listener for the search button
search.addEventListener('click', () => {
    const APIKey = '206f613b55d021237fcd3a8b5caa99a5';
    const city = document.querySelector('.search-box input').value.trim();

    if (city === '') return;

    // Fetch weather data from OpenWeatherMap API
    fetch(`https://api.openweathermap.org/data/2.5/weather?q=${city}&units=metric&appid=${APIKey}`)
        .then(response => response.json())
        .then(json => {
            if (json.cod === '404') {
                // Handle error: city not found
                container.style.height = '400px';
                weatherBox.style.display = 'none';
                weatherDetails.style.display = 'none';
                error404.style.display = 'block';
                error404.classList.add('fadeIn');
                return;
            }

            // Clear any previous error messages
            error404.style.display = 'none';
            error404.classList.remove('fadeIn');

            // Update weather information in the DOM
            const image = document.querySelector('.weather-box img');
            const temperature = document.querySelector('.weather-box .temperature');
            const description = document.querySelector('.weather-box .description');
            const humidity = document.querySelector('.weather-details .humidity span');
            const wind = document.querySelector('.weather-details .wind span');

            // Set weather image based on the weather condition
            switch (json.weather[0].main) {
                case 'Clear': image.src = 'images/clear.png'; break;
                case 'Rain': image.src = 'images/rain.png'; break;
                case 'Snow': image.src = 'images/snow.png'; break;
                case 'Clouds': image.src = 'images/cloud.png'; break;
                case 'Haze': image.src = 'images/mist.png'; break;
                default: image.src = 'images/default.png';
            }

            // Set weather details
            temperature.innerHTML = `${parseInt(json.main.temp)}<span>°C</span>`;
            description.innerHTML = `${json.weather[0].description}`;
            humidity.innerHTML = `${json.main.humidity}%`;
            wind.innerHTML = `${parseInt(json.wind.speed)} Km/h`;

            // Display the updated weather information
            weatherBox.style.display = 'block';
            weatherDetails.style.display = 'block';
            weatherBox.classList.add('fadeIn');
            weatherDetails.classList.add('fadeIn');
            container.style.height = '590px';
        })
        .catch(() => {
            // Handle network/API failure
            container.style.height = '400px';
            weatherBox.style.display = 'none';
            weatherDetails.style.display = 'none';
            error404.style.display = 'block';
            error404.innerHTML = ' Unable to fetch weather. Try again!';
            error404.classList.add('fadeIn');
        });
});