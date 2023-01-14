# Setting Up
### TOKEN
Create a `.env` file outside the bot folder
```
│   .gitignore
│   config.yml
│   LICENSE.md
│   poetry.lock
│   pyproject.toml
│   README.md
│   token.env  # here
└───bot
    │   config.py
    │   main.py
    ├───cogs
    │       announcements.py
    └───utils
            __init__.py
```

Then write 
token="ur discord token here, change this ofc"

### ABOUT COGS
Inside `cogs/` folder, we will put our Cogs in there. 

### ABOUT UTILS FOLDER
At bot/utils, we'll put our utility/helper functions in there.

### ABOUT MAIN
The only things we should put inside `main.py` are the things needed to setup the bot.

### CONFIGURATIONS
We have a configurations file named `config.yml` (DO NOT TOUCH THIS, this will be our production configurations). Since all developers have their own instance of the bot, you ***have*** to create your own config file at the root folder of our project. with the explicit name of `user-config.yml` and put copy the configs inside `config.yml` then change the configurations to suit your bot instance.

Example, inside your `user-config.yml` file. 
```yaml
bot:
  prefix: "!"
  token: !ENV "token"
  mod_roles: [] # Put all the mod roles (Role IDs of Moderator Roles) of your `server` inside this. We'll use it for testing administrator commands [925396246208860170, ...]

# more configurations about the bot
```

### Styling
- pls follow [PEP8](https://peps.python.org/pep-0008/) standard styling.
- always annotate your function parameters, and import the Class directly if ever
ex:

```py
from discord import Member, TextChannel, Interaction, ...
from discord.app_commands import command


@command()
async def test(self, interaction: Interaction, ...):
    ...
```

