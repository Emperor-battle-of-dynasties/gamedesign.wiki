Welcome to the Emperor: battle of dynasties wiki!

# GitHub Wiki HowTo
@Maintainers: Please do not upload any files directly or use external sources. Save them to correspondent Wiki git repository first and then reference from Wiki pages!

1. Get local copy of Wiki git:
```
    git clone https://github.com/Emperor-battle-of-dynasties/gamedesign.wiki.git
```


2. Add files locally to correspondent subfolder. For example /images/units/main_tank/03.jpg

Don't forget to execute:
```
    git add <file>
```

so git knows that something new arrived!


3. Commit and push changes 
```
    git commit -m "New main tank image added"
    git push origin
```


4. Reference image on Units page using Markdown tag (and relative path):
```
    ![](images/units/main_tank/03.jpg)
```

Note: Preview won't show image, but it will appear after saving the page (Preview is done from /Units/_preview subfolder that will be deleted after page saved) 