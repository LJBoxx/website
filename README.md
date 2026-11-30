# website
My personnal website source code.

It is pretty basic only using HTML and CSS, I felt like only using html and css is appropriate since I'm not really a front guy ;-;

For the artistic directive, I went with something still sober but also kind of mixing a datasheet and pcb style-ish vibe.

Visit [here](https://ljbox.fr) or [https://lj.box](https://lj.box) (i like to flex the url lol)

The website is hosted on my vps ! For security reasons, my nginx config wont be published but a pretty basic one should work if you want to fork this project.

## "build"

First clone the repo :
```
git clone https://github.com/LJBoxx/website.git
```

Then you can host this website using nginx or any web server, this basic block would work for nginx (make sure to clone into /var/www/html)
```
server {
    listen 80;
    server_name _;
    root /var/www/html/(foldername)/src;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

Alternatively you can use [servez](https://github.com/greggman/servez) to run locally 
