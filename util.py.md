```
#-*-coding:utf-8-*-
"""
author	: zhengyuanchun
date	: 2018-07-10
note	: A short test of yaml and parser test.
"""

class AttrDict(dict):
    """
    Make a Dictionary to a class-based attributes.
    Example:
        >>> d = AttrDict(x=1, y=2)
        >>> d.x 
        1
        >>> d.y = 3
    """

    def __init__(self, *args, **kwargs):
        super(AttrDict, self).__init__(*args, **kwargs)
        self.__dict__ = self

    def __getattr__(self, item):
        return self.__dict__.get(item)

import sys
import yaml
import argparse

parser = argparse.ArgumentParser()
parser.add_argument('config', help='Custom config in a YAML format')
parser.add_argument('-v', help='verbose mode')

def main(args=None):
    args = parser.parse_args(args)

if __name__ == "__main__":
    main()
```