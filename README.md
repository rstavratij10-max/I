(function () {
    'use strict';

    Lampa.Plugin.create({
        name: 'TonightWithKarina',
        version: '1.0.0',
        description: 'Сьогодні з Каріною ❤️',

        start: function () {

            // Додаємо кнопку в меню
            Lampa.Component.add('today_with_karina', {
                template: `
                    <div class="karina-banner">
                        <h1>Rustam & Karina Night ❤️</h1>
                        <p>Обираємо романтичний фільм...</p>
                        <button class="start-romance">Почати атмосферу</button>
                    </div>
                `,
                onReady: function () {

                    this.find('.start-romance').on('hover:enter', () => {
                        startRomanticTimer();
                    });

                }
            });

            Lampa.Menu.add({
                title: '❤️ Сьогодні з Каріною',
                component: 'today_with_karina'
            });
        }
    });

    function startRomanticTimer() {

        let seconds = 60;

        let overlay = $('<div class="romantic-overlay"></div>');
        $('body').append(overlay);

        let interval = setInterval(() => {
            overlay.text(`Початок через ${seconds} секунд...`);
            seconds--;

            if (seconds < 0) {
                clearInterval(interval);
                overlay.remove();
                openRandomRomanticMovie();
            }
        }, 1000);
    }

    function openRandomRomanticMovie() {

        // Жанр Romance в TMDB = 10749
        Lampa.Api.partNext({
            url: 'discover/movie?with_genres=10749&sort_by=popularity.desc',
            success: function (data) {
                let movies = data.results;
                let random = movies[Math.floor(Math.random() * movies.length)];

                Lampa.Activity.push({
                    url: random.id,
                    component: 'movie'
                });
            }
        });
    }

})();
