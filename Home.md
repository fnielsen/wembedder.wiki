Welcome to the wembedder wiki!

    become wembedder
    source ~/www/python/venv2/bin/activate
    cd ~/www/python/wembedder ; git pull
    webservice --backend=kubernetes restart # Takes several minutes
    tail -f ~/uwsgi.log  # look at web log
