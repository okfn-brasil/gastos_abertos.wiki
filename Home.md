# Welcome to the Gastos Abertos wiki!

## Local Enviroment Configuration

### Requirements

*  Python 2.7

Macosx

```brew update```
```brew install python```

Linux

```sudo apt-get install python-dev```

* VirtualEnv

```sudo pip install virtualenvwrapper```

ProTip: if you are using Oh-My-ZSH use virtualenvwrapper plugin 

### Config App

* ```git clone git@github.com:okfn-brasil/gastos_abertos.git```

* ```cd gasto_ sabertos```

* ```mkvirtualenv ga```

* ```easy_install numpy```

* ```python setup.py install```

* ```python manage.py initdb```

* ```python manage.py run````

* ```Acesse: http://localhost:5000/receita/2008```