https://github.com/DarkFenX/Eos/blob/8d8af6/const/eve.py

https://github.com/DarkFenX/Eos/blob/8d8af6/const/eos.py

You can follow the logic that EOS uses to build the effects here. Note that EOS seems to use the operandIDs to specifically guide the program logic to get needed info, and thus it's a bit harder to follow. The example given below simply keeps going until it reaches null for both arg1 and arg2, and for the most part disregards the operandID. You can either do this and THEN compare the value of the operandID to define what exactly you have, or you can go the route of EOS and make a switching path based on the operand you are working with at the time.

https://github.com/DarkFenX/Eos/blob/8d8af6/data/cache_generator/modifier_builder/expression_tree/etree2actions.py#L107




Effects are the building blocks of types and are what actualy make a type do something.
    In turn, each effect is made out of pre- and a post-expression


Each effect is made out of several expressions. Which in turn, can be made out of expressions themselves.

PreExpression of the effect. A preExpression is the expression that gets run when the module is activated"""


        PostExpression of the effect. A postExpression gets run when the module gets disabled.
        We do not use them for our undo implementation, however, some modules that do their stuff at end of run need these (like armor reps)
           

# Effect category actually describes type of effect, which determines
        # when it is applied - always, when item is active, overloaded, etc.


Each effect, besides few metadata fields, contains two references to expressions
    (roots of expression tree), which actually describe how effect should affect other items.

        # Operand of expression, field which each expression must have.
        # Describes actual effect of expression
        self.operandId = int(operandId) if operandId is not None else None


 # Arg attributes contain references to child expressions



dgmExpressions explaination

What is dgmExpressions? Say you have a Statis Webifier II on your ship and activate it on your target. What you are doing is activating an effect, decreaseTargetSpeed. Well this effect is expressed in dgmExpressions - it is basically a table that contains the information needed to compile an action - to take an attribute of one item and apply it to an attribute of another item.


For the longest time, dgmExpressions was not part of the SDE. To get access to it would require scraping the cache. It is for this reason that popular fitting tools such as pyfa and EVEHQ use a fairly manual process of representing the effects 

dgmExpressions is a very tricky table. The data is represented in a tree heirarchy, with the operandID usually defining what we're currently looking at or which path to take when condinuing down the nodes of the tree.

Every effect has a preExpression valu and postExpression value. These are mirror images of one another, and are used by CCP to apply the effect (pre) and remove the effect (post). 

It's best to learn with an example, so lets start with one. Let's consider a very simple module: the Shield Recharger II. We will focus on this one as it has only one effect and controls only one attribute on your current ship.

To start, lets first sneek a peek at the eventual outcome. The effect's expression eventually leads to this information:

effect modifyshieldrechargerate.py (id: 50) - build status is ok_full
  Modifier 1:
    state: online
    scope: local
    srcattr: shieldRechargeRateMultiplier 134
    operator: post_mul 6
    tgtattr: shieldRechargeRate (not penalized) 479
    location: ship
    filter type: None

We can see here that the source attribute shieldRechargeRateMultiplier on the Shield Recharger is applied to the shieldRechargeRate attribute of our ship, using the post_mul operation.

No, lets take a peek at the pre and post expression information for this effect. The pre ID is 439, and post is 440. We're only going to focus on the pre expression for this demonstration, as the process is basically the same.

Note: we will be referencing EOS's constant data for operand definitions.

Taking a look at the expressing in the dgmExpressions table, we have this information:

  {
    "expressionGroupID": null, 
    "expressionAttributeID": null, 
    "description": "", 
    "expressionValue": null, 
    "arg1": 438, 
    "arg2": 437, 
    "expressionName": "((CurrentShip->shieldRechargeRate).(PostMul)).AddItemModifier (shieldRechargeRateMultiplier)",
    "operandID": 6, 
    "expressionID": 439, 
    "expressionTypeID": null
  }, 

We will call this the root expression. There are three important data points here: arg1, arg2, and operandID. operandID defines this expression as:

    # Applies modification directly to some item,
    # format: ((location->targetAttribute).(operator)).AIM(sourceAttribute)
    add_itm_mod = 6

So this expression applies modification directly to an item (which makes sense, we are directly modifying the shield recharge rate). 

arg1 and arg2 point to expressions of their own. Every expression will have different meanings for these. For root expressions, arg1 will eventually get us the operand and the target information, and arg2 defines the src attribute. Lets find the src attribute now as that's easiest. Pulling up the information on arg 2 reveals:

  {
    "expressionGroupID": null, 
    "expressionAttributeID": 134, 
    "description": "", 
    "expressionValue": null, 
    "arg1": null, 
    "arg2": null, 
    "expressionName": "shieldRechargeRateMultiplier", 
    "operandID": 22, 
    "expressionID": 437, 
    "expressionTypeID": null
  }, 

We will call this the src expression. You can see here the operand is 22 and it does not have an arg1 or arg2, which is a good sign that this is as far as this branch goes, and we will be extracting useful information from this. The operand is simply telling us that this is defining an attribute, the name of which is expressionName and the id expressionID. S this is good, we have our source attribute ID from the eventual outcome.

Now onto root's arg1. As stated before, this defines the target attribute and the operator. Lets take a look at it's data:

  {
    "expressionGroupID": null, 
    "expressionAttributeID": null, 
    "description": "", 
    "expressionValue": null, 
    "arg1": 10, 
    "arg2": 2734, 
    "expressionName": "(CurrentShip->shieldRechargeRate).(PostMul)", 
    "operandID": 31, 
    "expressionID": 438, 
    "expressionTypeID": null
  }, 

Lets call this the Target/Operator expression. arg1 of this expression will tell us more about the operator, while arg2 will tell us about the target. Lets expand on arg1:

  {
    "expressionGroupID": null, 
    "expressionAttributeID": null, 
    "description": "Post-multiplying association", 
    "expressionValue": "PostMul", 
    "arg1": null, 
    "arg2": null, 
    "expressionName": "PostMul", 
    "operandID": 21, 
    "expressionID": 10, 
    "expressionTypeID": null
  }, 

Lets call this the operator expression. Operand 21 defines this expresion as the operator of the effect, and expression name is the actual operation. Se we have another data point for our result: the operator

Now for arg2 of the Target/Operator expression:

  {
    "expressionGroupID": null, 
    "expressionAttributeID": null, 
    "description": null, 
    "expressionValue": null, 
    "arg1": 4, 
    "arg2": 2705, 
    "expressionName": "CurrentShip->shieldRechargeRate", 
    "operandID": 12, 
    "expressionID": 2734, 
    "expressionTypeID": null
  }, 

We'll call this the Target expression. the operand ID is: Joins target items and attribute into target definition. This will define both the target attribute and target itself

  {
    "expressionGroupID": null, 
    "expressionAttributeID": null, 
    "description": "Index of affecting ship in environment", 
    "expressionValue": "Ship", 
    "arg1": null, 
    "arg2": null, 
    "expressionName": "CurrentShip", 
    "operandID": 24, 
    "expressionID": 4, 
    "expressionTypeID": null
  }, 

You can see here that the target is "Ship" which is defined as the current ship (the one projecting the effect).

  {
    "expressionGroupID": null, 
    "expressionAttributeID": 479, 
    "description": null, 
    "expressionValue": null, 
    "arg1": null, 
    "arg2": null, 
    "expressionName": "shieldRechargeRate", 
    "operandID": 22, 
    "expressionID": 2705, 
    "expressionTypeID": null
  }, 

And here is the target attribute, or the attribute on your ship that will be affected. 


This was a simple example. There are more complicated effects out there, ones that are filtered based on skills, one that are applied to certain groups of items, and special nolvoty effects. The operandID is the key to determining what exactly an expression is trying to portray, and EEOS provides a short description of each one.
