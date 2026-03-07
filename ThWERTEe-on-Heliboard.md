#### Heliboard Layout Map

![ThWERTEe Mobile Layout Map](https://github.com/JuGriz/ThWERTEe-Shavian-Keyboard/blob/main/images/ThWERTEe_mobile.png)

## Installing on Heliboard

Installing on [Heliboard](https://github.com/Helium314/HeliBoard) is straightforward, and creating/editing layouts is relatively [well-documented](https://github.com/Helium314/HeliBoard/wiki/2.-Layouts):

1. **Open the Heliboard settings:** <br/>
Either tap Heliboard in your apps, or long-press the comma `,` and slide it to the settings `⚙` icon. 

2. **Add a new language profile:** <br/>
Tap <ins>Languages & Layouts</ins> at the top, and then either <ins>No language</ins> or <ins>English</ins> in your locality. <br/>
<ins>No language</ins> is currently the only option that will let you automatically add Shavian words to a dedicated internal dictionary (titled "zz"), so I strongly recommend using that option. 

3. **Create a new keyboard layout file:** <br/>
At the top, under <ins>Layout</ins>, tap the 🞣 icon. An ephemeral will pop up about adding custom layouts; just tap <ins>OK</ins>. 

4. **Copy the code:** <br/>
Switch over to your browser (or however you're accessing this repo), open [ThWERTEe.json](https://github.com/JuGriz/ThWERTEe-Shavian-Keyboard/blob/main/ThWERTEe.json), and copy the code to your clipboard. (Technically this step can be done at any point before the next step.)

5. **Paste the code into the layout file:** <br/>
Name your layout file at the top; "ThWERTEe" makes the most sense, but you do you. Paste the code in the next text field and press <ins>Save</ins>. 

> [!NOTE]
If the <ins>Save</ins> button is greyed out and you can't tap it, it means that the code is out of format; go back and re-copy it from the repo. <br/>
If you were further customizing the layout on your own, you can also check your formatting for errors [here](https://jsoneditoronline.org/) and/or check [the docs](https://github.com/Helium314/HeliBoard/wiki/2.-Layouts).

6. **Customize the rest of your settings:** <br/>
Experiment with the layout settings until everything works for you.<br/>
See the [Heliboard Performance Settings](#heliboard-performance-settings) for details on what generally works.

7. **Use your new layout:** <br/>
Switch to your new layout by holding down comma `,` and swiping to the language switch `🌐` icon. If you'd prefer a designated key to switch language, go to <ins>Preferences</ins> > <ins>Additional keys</ins> > <ins>Language switch key</ins>. 

**You should now be able to type in Shavian on the ThWERTEe layout on Heliboard!**

***

## Heliboard Performance Settings 

#### Popup Settings
- The <ins>Popup key order</ins> hierarchy should be: 
<ins>Layout</ins> > <ins>Number row</ins> > <ins>Symbols</ins>.
- The <ins>Hint source</ins> heirarchy should be: 
<ins>Layout</ins> > <ins>Symbols</ins> > <ins>Number row</ins>.
- <ins>Language</ins> and <ins>Language (priority)</ins> don't really matter, even if your layout isn't set to <ins>No language</ins>. Heliboard would need to add a Shavian-dedicated .txt file to [locale_key_texts](https://github.com/Helium314/HeliBoard/tree/2fde28c19f9ec340e0669d15793f7086171a4f65/app/src/main/assets/locale_key_texts) with character associations for those two settings to work. 