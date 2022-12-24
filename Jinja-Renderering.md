## How to Use Jinja

Jinja2's documentation is pretty extensive, and is capabilities are wide. This is why we gave the option to leverage Jinja. You can checkout Jinja2 [here](https://palletsprojects.com/p/jinja/).

An example of a XML file using Jinja (that we are going to use for the next section) is

```xml
<discord>
    <embed key="balance">
        <title>Hello {{player.name}}</title>
        <colour>cyan</colour>
        <fields>
            <field>
	        <title>Balance Remaining</title>
		<value>${{player.balance}}</value>
	    </field>
	</fields>
    </embed>
</discord>
```

_This file was stored in the ~/templates/ directory as "balance.xml"_

-------

## Using Jinja Manager

To use the Jinja XML Renderer is simple, there are two ways of using it. The first way is to decorate the commands

```py
from dataclasses import dataclass
from jinja import Environment

import discord.ext.commands
import qalib

@dataclass
class Player:
    name: str
    balance: float

@bot.command()
@qalib.jinja_manager("balance.xml", Environment("templates"))
def balance(ctx, name):
    await ctx.rendered_send("balance", keywords={"player": Player(name, 1000.0)})


```

There is also the manual way of instantiating the Jinja Manager
```py
from dataclasses import dataclass
from jinja import Environment

import discord.ext.commands
import qalib

@dataclass
class Player:
    name: str
    balance: float

@bot.command()
def balance(ctx, name):
    manager = qalib.JinjaManager("balance.xml", Environment("templates"))
    await ctx.rendered_send("balance", keywords={"player": Player(name, 1000.0)})
```


Once you have identified