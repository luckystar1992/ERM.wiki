ERM    
  --config    
    ——default.yaml    
  --filters   
  --log    
  --model    
  ——utils.py    

default.py
```python
name: default
description: a default yaml file

# general settings, can be overwrite in custom yaml
tf_min_version: 1.5   # minimum tensorflow version
cpu_only: False       # only CPU can be used when training
gpu_list: [0,1]       # GPU device ids list
soft_placement: True  # set allow_soft_placement
log_device: True      # set log_device_placement
allow_growth: True    # allow GPU memory allocation to change during runtime
max_fraction: 1.0     # if set allow_growth, set a maximum fraction factor

# model settings, maybe get an optional combination after serval training
embedding_size: 200   # size of the embeddings
max_length: 50        # maximum length of input/output sequences
cell_type: LSTM       # one of the [LSTM, GRU, DropoutGRU]
layers: 1             # stack layers
bidirectional: True   # using an bidirectional RNN layers
character: False      # whether using character level corpus
subwords: False       # whether using sub words
batch_size: 32        # size of examples used when updating weights
epochs: 1000          # how many iterations running
loss: []              # loss functions
optimizer: adam       # optimizers choose during training
learning_rate: 0.01   # the learning rate of weights update
learning_rate_decrease: 0.001   #
min_learing_rate: 0.0001        # minimum value of learning rate

weight_scale: 0.1 # if null, initialize weights to TF defaults, otherwise to normal distribution with this stdev

# task settings
log_file: log.txt
data_prefix: dev
```

util.py
```python
#-*-coding:utf-8-*-
"""
author	: zhengyuanchun
date	: 2018-07-10
note	: A short test of yaml and parser test.
"""

import logging
import yaml
import argparse
import os
import sys
from pprint import pformat

BASEDIR = os.path.dirname(os.path.abspath(__file__))    # get the project directory
PYTHON_VERSION = sys.version.split(' ')[0]              # get python version (example: '3.6.3')

class AttrDict(dict):
    """
    Make a Dictionary to a class-based attributes.
    Example:
        >>> d = AttrDict({'x':1, 'y':2})
        >>> d.x
        1
        >>> a = AttrDict(x=1, y=2)
        >>> d['y']
        2
    """

    def __init__(self, *args, **kwargs):
        super(AttrDict, self).__init__(*args, **kwargs)
        self.__dict__ = self # dark magic

    def __getitem__(self, item):
        """query a item with dict methods, if the key does not exist,
        raise a KeyError
        """
        query = self.__dict__.get(item)
        if query:
            return query
        else:
            raise KeyError

    def __getattr__(self, item):
        """query a attr with dot methods, if the attribute does not exist,
        raise a AttributeError
        """
        query = self.__dict__.get(item)
        if query:
            return query
        else:
            raise AttributeError

parser = argparse.ArgumentParser()
parser.add_argument('config', help='Custom config in a YAML format')
parser.add_argument('-v', help='verbose mode')
parser.add_argument('-name', help='name of current task')

class ArgsMissingException(Exception):

    def __init__(self, errorinfo):
        super(ArgsMissingException, self).__init__()
        self.errorinfo = errorinfo

    def __str__(self):
        return self.errorinfo

class Config(object):
    """ A config parser class, can be used by many modules.
    """

    def __init__(self, default=None):
        if default is None:
            self.defaultYaml = os.path.join(BASEDIR, 'config/default.yaml')
        self.__parser = None
        super(Config, self).__init__()

    # todo: update `Config` class to a singleton class
    def parse(self, parser):
        """ set and cmd-line parser and get the custom yaml config """
        log('begin parse cmd-line args')
        args = parser.parse_args()
        args = AttrDict(args.__dict__)

        # if not set a custom yaml settings file, raise an Exception
        if args.config is None:
            error('Missing positional args, please set a custom config at first.')
            raise ArgsMissingException("Missing positional args")

        # read custom yaml settings, using the custom config path
        self.customYaml = os.path.join(BASEDIR, args.config)
        with open(self.customYaml, encoding="utf8") as f:
            log('begin parse default yaml')
            config = AttrDict(yaml.safe_load(f))

        # read default yaml settings
        with open(self.defaultYaml, encoding="utf8") as f:
            log('begin parse custom yaml')
            default_config = AttrDict(yaml.safe_load(f))

        # reforce cover setting with cmd-line args
        for k, v in vars(args).items():
            if v is not None:
                config[k] = v

        # load default settings from default yaml config
        for k, v in default_config.items():
            config.setdefault(k, v)

        # if not set a log file
        if config.log_file:
            create_logger(os.path.join(BASEDIR,'log',config.log_file))

        return config


def create_logger(log_file=None, level=logging.INFO):
    """
    create an logger with a basic logging level
    
    :param log_file: if set a log file, log will be write into this file 
    :param level: a basic logging level, default is INFO
    :return: 
    """
    formatter = logging.Formatter(fmt='%(asctime)s %(filename)s [%(levelname)s] %(message)s', datefmt='%m/%d %H:%M:%S')
    if log_file is not None:
        os.makedirs(os.path.dirname(log_file),exist_ok=True)
        handler = logging.FileHandler(log_file)
        handler.setFormatter(formatter)
        logger = logging.getLogger(__name__)
        logger.addHandler(handler)

    handler = logging.StreamHandler()
    handler.setFormatter(formatter)
    logger = logging.getLogger(__name__)
    logger.addHandler(handler)
    logger.setLevel(level)
    return logger

def log(msg, level=logging.INFO):
    """ A default log writer, and INFO is a default level
    """
    logging.getLogger(__name__).log(level, msg)

def debug(msg):
    log(msg, level=logging.DEBUG)

def warn(msg):
    log(msg, level=logging.WARN)

def error(msg):
    log(msg, level=logging.ERROR)

if __name__ == "__main__":
    print(PYTHON_VERSION > '3.7')
    config = Config().parse(parser)
    for k, v in sorted(config.items(), key=lambda item:item[0]):
        log('  {:>20} : {}'.format(k, pformat(v)))
```