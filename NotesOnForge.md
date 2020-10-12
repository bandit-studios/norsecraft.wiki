# Forge Notes
Frankly, modding is a different beast than most of the programming work I've encountered in my day-to-day.

There seem to be a handful fo concepts that we're clear to me from the beginning that cost me a lot of time and frustration.  I'm going to explain them here in hopes of reducing headaches.



## Event Bus

Documented [here](https://mcforge.readthedocs.io/en/1.16.x/events/intro/), the event bus calls the functions that are subscribed to it.  This is often the only way to tie into many vanilla events. 

A few of them are noted here.

- BiomeLoadingEvent
- WorldLoadEvent
- VillagerTradesEvent
- TickEvent
- GuiOpenEvent


## Access transformers

Access transformers are magic that allow use to modify the access specifications of fields and methods in the core minecraft code.


