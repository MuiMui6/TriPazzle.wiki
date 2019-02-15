Welcome to the Pazzle wiki!

Start Command(Windows 10で確認済み)

 git clone https://github.com/MuiMui6/Pazzle.git
 cd SM32
 ssh-keygen -t rsa(※１回やってるなら省いてOK)
 composer install（又はcomposer update）
 cp .env.example .env
 php artisan key:generate
 ※composer require laravel/homestead --dev(「vendor\\~」がエラーが起きる場合に実行するコマンドです。)
 vendor\\bin\\homestead make
 vagrant up
 vagrant ssh
 cd code
 php artisan migrate --seed