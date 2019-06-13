Hi, I'm Raz. I thought making this was a good idea.

Here's how to use it:

# Adding the enum entry
Similar to adding new Card Colors to the game, your intent needs to be added to the intent list, and you do that by doing the following:
```java
import com.evacipated.cardcrawl.modthespire.lib.SpireEnum;
import com.megacrit.cardcrawl.monsters.AbstractMonster;

public class YourIntentEnum {
	@SpireEnum
	public static AbstractMonster.Intent YOUR_INTENT_HERE;
}
```
Important to note: If you want your intent to display the vanillagame damage number, it needs to have "ATTACK" somewhere in its name.

# Custom Intent
Your intent needs to be extended from the class "razintent.abstracts.CustomIntent".
An example:
```java


public class YOURINTENT extends CustomIntent {
    //That's just how I do IDs, you might do it differently.
    public static final String ID = YourMod.MOD_NAME + ":your_intent";

    //For Localization. See https://github.com/daviscook477/BaseMod/wiki/Custom-Strings for more infos on that.
    private static final UIStrings uiStrings;
    private static final String[] TEXT;

    /**
     * First parameter (Intent) is your Intent from the class above
     * Second one (String) is the headline of your intent in its tooltip window when you hover over the enemy
     * Third one (String) contains the path to the image you want floating above the enemy head (128x128 with plenty of spacing, just like with custom relics)
     * Fourth one (String) contains the path to the image you want in the tooltip window (64x64, no spacing needed)
     * Fifth one (Optional String) is a String that is displayed in the tooltip window if you don't override the description() Method.
    */
    public YOURINTENT() {
        super(YourIntentEnum.YOUR_INTENT_HERE, TEXT[0],
                YOURMOD.getResourcePath("ui/intent/ABOVE_ENEMY.png"), //These are just the paths to my images.
                YOURMOD.getResourcePath("ui/intent/IN_TOOLTIP.png"),  //Will differ for yours, of course.
                "OPTIONAL STRING HERE");
    }
    
    /**
     * (Optional)
     * The return value of this function is displayed in the tooltip window.
     * If you do not override this, the fifth parameter of CustomIntent's constructor will be displayed instead.
    */
    @Override
    public String description(AbstractMonster mo) {
        String result = TEXT[1];
        result += ReflectionHacks.getPrivate(mo, AbstractMonster.class, "intentDmg");
        result += TEXT[2];
        result += TEXT[3];

        return result;
    }

    /**
     * (Optional)
     * If you want custom strings to display where the damage number usually is, you can use this method.
     * It adjusts for stringlengths above 5 by displaying the message to the left, so it stays centered on your intent.
     * You can put in newlines like in the example with " NL ", if you need that.
    */
    @Override
    public String damageNumber(AbstractMonster am) {
        return "whatever you want NL me to be, baby";
    }

    /**
     * (Optional)
     * This allows you to add visual effects like the little green swirls on the debuff intent.
     * The return value determins the interval how often it is called, in seconds.
    */
    @Override
    public float updateVFXInInterval(AbstractMonster mo, ArrayList<AbstractGameEffect> intentVfx) {
        AbstractGameEffect sb = new DebuffParticleEffect(mo.intentHb.cX, mo.intentHb.cY);
        sb.renderBehind = false; //True means it's rendered behind the intent icon, if possible.

        intentVfx.add(sb); //The important part.
        //intentVfx is a private field in mo, I added it to the methodparams so people wouldn't have to add Reflectionhacks themselves.

        return 2.0F; //Executed every 2 seconds.
    }

    //If you do not like this method of updating VFX for whatever reason, you can also override
    /*
    @Override
    public void updateVFX(AbstractMonster mo) {
        ...
    }
    */
    //But why would you? The one above does all the work for you.

    //Standard procedure for getting localization strings.
    static {
        uiStrings = CardCrawlGame.languagePack.getUIString(ID);
        TEXT = uiStrings.TEXT;
    }
}
```

# Telling everyone your intent exists
In your mod's receivePostInitialize method, add
```java
    RazIntent.addIntent(new YOURINTENT());
```
And that's it, you're done! Now, when your monster acts using the intent that you @SpireEnum'd, it should all be as you want it to be!



### Just for completion's sake: A localizationfile that would work with this
\<projectroot\>/src/main/resources/localization/eng/UIStrings.json
```
{

  ...

  "YOURMOD:your_intent": {
    "TEXT": [
      "High Quality Intent",
      "This enemy intends to NL do something involving the number #b",
      " and ",
      "Stuff."
    ]
  }
}
```