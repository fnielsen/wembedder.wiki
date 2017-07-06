Welcome to the wembedder wiki!

    become wembedder
    source ~/www/python/venv/bin/activate
    cd ~/www/python/wembedder ; git pull
    webservice --backend=kubernetes python restart # Takes several minutes
    tail -f ~/uwsgi.log  # look at web log

Documentation available at [https://wikitech.wikimedia.org/wiki/Help:Tool_Labs/Web#python_.28Python3_.2B_Kubernetes.29].