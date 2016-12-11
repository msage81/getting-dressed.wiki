Problem:
You are currently in your house wearing your PJ’s. You must get fully dressed and leave the house.
Your challenge is to programmatically process a list of getting dressed commands, enforce related rules, and display appropriate output.
Inputs:
* Temperature type (one of the following)
 * HOT
 * COLD
* Comma separated list of numeric commands


Rules:
* You start in the house with your PJ’s on
* Pajamas must be taken off before anything else can be put on
* Only 1 piece of each type of clothing may be put on
* You cannot put on socks when it is hot
* You cannot put on a jacket when it is hot
* Socks must be put on before footwear
* Pants must be put on before footwear
* The shirt must be put on before the headwear or jacket
* You cannot leave the house until all items of clothing are on 
(except socks and a jacket when it’s hot)
* If an invalid command is issued, respond with “fail” and stop processing commands
