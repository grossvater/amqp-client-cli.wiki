```
git clone git@github.com:grossvater/amqp-client-cli.git
cd amqp-client-cli

# this branch adds the option -H for passing AMQP headers and -o for saving reply message
git checkout fork-patches

# install into ~/.local
python setup.py install --user
```

```
python -m amqp_client_cli.main -h
```