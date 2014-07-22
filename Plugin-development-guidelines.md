### Plugin development guidelines ###
**If you plain to develop a plugin for inclusion in a future release,
please observe the following guidelines and conventions.**

-------------------------------------------------------------------------------

- **Write the python-side part with respect of the [PEP8 convention]**

    It eases code visibility for other users, and maintains coherence with the
    framework's core (which obeys to the same coding style).


- **Never use a PHP function that appeared after PHP 4.3.0 in the payload**

    Considering recent statistics, PHP versions below 4.3.0 are extremely rare.
    Therefore, the framework should work with most of webservers running PHP,
    so keeping the minimum supported version to 4.3.0 is the minimum we can do.


- **Privilegiate a small PHP payload, and a bigger python code.**

    This way, the plugin maximises its chances to be executable in a single
    request, event with drastical server limitations.
    Keep in mind the the python plugin code (plugin.py) is executed from
    attacker side, while the php payload (*.php) is dynamically loaded
    in HTTP requests designed to the target server.

-------------------------------------------------------------------------------
#### *Special note* ####
*Assuming that the API documentation is currently incomplete on the wiki,
consider reading existing plugins to see how they are implemented.*

A special debugging core control tool is also available in order
to get API documentation from python docstrings:

```python
phpsploit > corectl python-console

Phpsploit corectl: python console interpreter

>>> import api
>>> print(api.plugin.name)
plugin_example
>>> help(api)
```

[PEP8 convention]: http://legacy.python.org/dev/peps/pep-0008