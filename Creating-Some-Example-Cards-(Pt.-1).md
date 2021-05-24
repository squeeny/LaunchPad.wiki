# Creating Cards (Pt. 1)
 
 In this brief Tutorial, we'll create an attack, skill and power which mimic cards from the basegame.
 (But only Attack has been implemented for now) 

 This will serve as an example on how to create cards if you wanted to make a custom character.

 Before you start making the cards, you'll need to add some things to your mod to support making new cards.

 1) You'll need to add EditStringsSubscriber and its corresponding method receiveEditStrings() into your main mod file. Add EditStringSubscriber in a 
 similar way to how PostInitializeSubscriber is added in the mod, and add receiveEditStrings() like how receivePostInitialize() is in the mod already.

 2) Next, you'll want to create a CardStrings json in your resources folder. Create CardStrings.json in (modResources\localization\eng)

 3) In your receieveEditStrings() method, add the following line of code.

 ```
BaseMod.loadCustomStringsFile(CardStrings.class, getModID() + "Resources/localization/eng/Cardstrings.json");
 ```
# Example Attack: Bash

![bash](https://github.com/squeeny/LaunchPad/blob/main/github_resources/Bash.png)

 Bash is an attack card that deals 8 (10) damage and applies 2 (3) Vulnerable. We'll make this card as an example.
 We'll use this template as an example, and this guide will guide you through the properties of this.

```
public class NotBash extends CustomCard {

    public final static String ID = makeID(NotBash.class.getSimpleName());
    public final static CardStrings cardStrings = CardCrawlGame.languagePack.getCardStrings(ID);
    private static final String NAME = cardStrings.NAME;
    private static final String DESCRIPTIONS = cardStrings.DESCRIPTION;

    private static final int COST = 2;
    private static final int ATTACK = 8;
    private static final int UPG_ATTACK = 2;
    private static final int VULNERABLE = 2;
    private static final int UPG_VULNERABLE = 1;

    public NotBash() {
        super(ID, NAME, "red/attack/bash", COST, DESCRIPTIONS, CardType.ATTACK, CardColor.RED, CardRarity.BASIC, CardTarget.ENEMY);

    }

    @Override
    public void upgrade() {

    }

    @Override
    public void use(AbstractPlayer p, AbstractMonster m) {

    }
}
```
 This is how you lay out of a card in Slay The Spire. 
 We list a bunch of properties so that the game can understand what we want to do.

 1) We create an ID for the card. In this case, it's our modID appended with our class name. So, our card's ID becomes modID:NotBash.
 2) We load the cardStrings that we laid the framework from earlier in this tutorial. (We'll add localization for the card later.)
 3) We then give the card a bunch of variables that we use for properties of the card. We'll implement these into the card soon.
 4) We also have an initial method for defining the card, alongside a method for what the card does when upgraded, and what the card does on use.

 As we know earlier, Bash is an attack that does 8 damage, so we'll set the damage of the card to the ATTACK variable we specified earlier. Put this in 
 the constructor (NotBash()) of your card.
 ```
 damage = baseDamage = ATTACK;
 ```
 We also know that Bash applies two Vulnerable, so we'll set another property of the card, the magicnumber (a variable not scaled by powers) to the 
 VULNERABLE variable we specified earlier. Implement this the same way as you implemented the damage.
 ```
 magicNumber = baseMagicNumber = VULNERABLE;
 ```

 Next, we'll denote what happens when the card is upgraded.
 First, let's implement the method used by the basegame to change the card's name to an upgraded state. This changes the card's name and marks it as 
 upgraded.
 ```
 upgradeName();
 ```
 Then, we'll add methods to change the properties of the card.
 ```
        upgradeDamage(UPG_ATTACK);
        upgradeMagicNumber(UPG_VULNERABLE);
 ```
 These methods increase the respective variables by the parameter passed, respectively.
 
 Finally, we'll denote what happens when the card is played. The basegame uses a method called "actions", which is a FIFO queue that resolves elements 
 one at a time. Our card will add two actions to this queue:

 1) Add an action which applies damage to the enemy.
    We'll do this by queueing a damageAction into the actionManager.
    ```
    addToBot(new DamageAction(m, new DamageInfo(p, this.damage, this.damageTypeForTurn), AbstractGameAction.AttackEffect.BLUNT_HEAVY));
    ```
    In this method, we're queueing an action, which targets the monster, does the damage of the card, alongside with an attackEffect (visual effect)

 2) Applying Vulnerable To The Enemy
  We do this by queueing an ApplyPowerAction, which allows various buffs or debuffs to be applied to a target.
  ```
  addToBot(new ApplyPowerAction(m, p, new VulnerablePower(m, this.magicNumber, false), this.magicNumber));
  ```
  This action Applies Vulnerable to the monster, telling the action that it is applied by p (the player), and the amount, as determine in the card's 
  magic number of how much vulnerable to apply.

 And that is how you make your first functional card, code wise. Let's add the localization text, actually add the card to the game via basemod, and use 
 it ingame.

# Adding the card via BaseMod.

 You'll need to add another Subscriber to your main mod file, this time EditCardsSubscriber and it's proceeding method, receiveEditCards().
 You've already implemented a subscriber like this before you started making the card, so follow how you added those methods.

 Next, in receiveEditCards(), you'll want to add a line of code which actually adds the card.
 ```
 BaseMod.addCard(new NotBash());
 ```
 Replace the class of the card with your actual class. 
 
# Adding the localization of the card.

 Now, it's time to add the localization text for the card. We already created the framework for localization, we just need to add strings.
 In your CardStrings.json, you'll want to follow the following format.
 ```
  "${ModID}:YourCardName": {
    "NAME": "(NAME)",
    "DESCRIPTION": "(DESCRIPTION)"
  },
 ```
 In this guide, we have made a card called NotBash, so we'll change YourCardName to NotBash, so it is recognized by our card.
 We can set the NAME field to anything we want, but for this we'll call it "Not Bash"
 For the Description, we copy the formatting of the basegame.
 ```
 Deal !D! damage. NL Apply !M! Vulnerable.
 ```
 The basegame !D! takes the value of the card's damage, and the !M! does the same for the card's magicnumber.
 Our final Json should look something like this.
 ```
   "${ModID}:NotBash": {
    "NAME": "Not Bash",
    "DESCRIPTION": "Deal !D! damage. NL Apply !M! Vulnerable."
  },
 ```
 Package your mod, by using Maven Package, and then load your mod via modTheSpire.

 Next, we'll use the baseMod console to actually play our card.
 If you don't have the console enabled, enable it in baseMod's console.
 
 While in a combat, press baseMod's console key, and type:
 ```
 hand add (yourModID):NotBash
 ```
 Ta-da! Your card is now in the game. Try playing it on an enemy!
