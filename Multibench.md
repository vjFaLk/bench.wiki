A multibench setup allows you to have multiple code bases and configurations on the same system. Creating a new bench is very straightforward, you just need to run : 

`bench init [bench-name]`, preferably in your home directory and let it install dependencies. 

The biggest advantage to a multibench setup is that you can have different kinds of setups, i.e Development and Production on the same system. A multi-production / multi-development setup is also fine. 

For production setup you will have to run `bench setup nginx` after creating a new site