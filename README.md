**HOW TO BLACKLIST CLOTHING SLOTS IN ILLENIUM-APPEARANCE (REMOVE ITEMS FROM MENU)**

🧠 GhostCore Guide – Blacklisting Items in illenium-appearance

**❗ Problem**
You want to remove certain clothing items from the menu
Players can access restricted chains, watches, or props
No clear guide on how to properly blacklist slots

**💡 What is Blacklisting?**

Blacklisting removes specific drawables (clothing IDs) from the clothing menu so players cannot select them and will have to purchase at a shop.

**📂 Where to Find It**

Go to:

illenium-appearance/shared/blacklist.lua
🧱 Basic Structure


Config.Blacklist = {

    male = {
    
        hair = {},
        
        components = {
        
            masks = {},
            
            upperBody = {},
            
            lowerBody = {},
            
            bags = {},
            
            shoes = {},
            
            scarfAndChains = {},
            
            shirts = {},
            
            bodyArmor = {},
            
            decals = {},
            
            jackets = {}
        },
        props = {
            hats = {},
            
            glasses = {},
            
            ear = {},
            
            watches = {},
            
            bracelets = {}
        }
    },
    female = {
        -- same structure
    }
}
🔧 How to Blacklist a Slot

You add entries like this:

scarfAndChains = {
    { drawables = {1} },
    
    { drawables = {6} },
    
    { drawables = {20} }
}

**👉 This removes those specific drawable IDs from the menu.**

**🧠 Real Example (Props)**
ear = {
    { drawables = {17} },
    
    { drawables = {2} },
}
watches = {
    { drawables = {2} },
    
    { drawables = {4} },
    
    { drawables = {12} },
}
**⚠️ Important (People Mess This Up)**

You must follow the exact structure:
{ drawables = {ID} }
NOT just:
{1, 2, 3} ❌

**🚫 What Happens After Blacklisting**

Item disappears from clothing menu
Players can’t select it manually

BUT…

👉 The item still exists in the game

**🔥 How to Still Use Blacklisted Items**

If you want those items usable:

Create an item (ex: chain, watch, etc.)
Make it usable via script
Apply the clothing when used
I have a free available script gc-jewelry you can us if dependencies match your setup: https://github.com/ghostcorefivem-byte/gc-jewelry

**👉 This lets you:**

lock items behind jobs
sell exclusive clothing
control access properly
**💡 Pro Tips**
Separate male/female configs properly
Always test drawable IDs before blacklisting
Don’t over-blacklist (can break outfits)
Use this for:
gang chains
exclusive drip
whitelist clothing

✍️ Author
**GhostCore Scripts**
