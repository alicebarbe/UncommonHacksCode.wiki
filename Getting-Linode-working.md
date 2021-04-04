This guide was extremely useful: [https://www.linode.com/docs/guides/flask-and-gunicorn-on-ubuntu/](https://www.linode.com/docs/guides/flask-and-gunicorn-on-ubuntu/)

The only real change: the command that worked for me in place of something like 

`gunicorn -w 3 flask_app:app` 

(as listed in the tutorial) was 

`command=gunicorn --bind 0.0.0.0:8000 moodmemes.app:app`

(from the home directory).

Hence, in `/etc/supervisor/conf.d/moodmemes.conf`:
```
[program:moodmemes]
directory=/home
command=gunicorn --bind 0.0.0.0:8000 moodmemes.app:app
autostart=true
autorestart=true
stopasgroup=true
killasgroup=true
stderr_logfile=/var/log/moodmemes/moodmemes.err.log
stdout_logfile=/var/log/moodmemes/moodmemes.out.log
```
