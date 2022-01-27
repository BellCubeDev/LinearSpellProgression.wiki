Linear Spell Progression has its own format for plugins. First, download the Plugin Development Kit from [releases](../../releases). Below is an overview of the plugin and a guide to editing it. For testing, use [Don't Eat Spell Tomes](https://www.nexusmods.com/skyrimspecialedition/mods/43095/).

# Plugin Structure

The plugin is made of a Package and at least 4 FormLists, arranged in a tree structure.
<details>
  <summary>Image-based diagram</summary>
  <img src="https://raw.githubusercontent.com/BellCubeDev/LinearSpellProgression/main/Images/LSP%20Master%20List%20Format.svg" alt="There's an image here with a diagram. Don't worry, a text-based version is shown below!">
</details>
<details>
  <summary>Text-based diagram</summary>
<!-- That's a comment!
GitHub didn't like my list mixing, so raw HTML it is.
<ul> = Unordered List
<ol> = Ordered List
<li> = List Item
Use a slash before the tag (e.g. </ul>) to make a closing tag.
This is a comment closing!-->
<ul><li>Master List (in LinearSpellProgression.esl)<ul type="disc">
  <li>YOUR Plugin!
    <ol type="1" start="0">
      <li>Spell Tomes
        <ol type="1" start="0">
          <li>Some Spell Tome (Repeatable)</li>
          <li>Some Spell Tome (Repeatable)</li>
          <li>Some Spell Tome (Repeatable)</li>
        </ol>
      </li>
      <li>Spells
        <ol type="1" start="0">
          <li>Matching Spell (repeatable)</li>
          <li>Matching Spell (repeatable)</li>
          <li>Matching Spell (repeatable)</li>
        </ol>
      </li>
      <li>Prerequisites
        <ol type="1" start="0">
          <li>Spell 0's Prerequisites<ul type="square">
            <li>Single Spell</li>
            <li>Requirements List
              <ul type="circle">
                <li>Some Spell (Repeatable)</li>
                <li>Some Spell (Repeatable)</li>
                <li>Some Spell (Repeatable)</li>
              </ul>
            </ul></li>
          <li>Spell 1's Prerequisites<ul type="square">
            <li>Single Spell</li>
            <li>Requirements List
              <ul type="circle">
                <li>Some Spell (Repeatable)</li>
                <li>Some Spell (Repeatable)</li>
                <li>Some Spell (Repeatable)</li>
              </ul>
            </ul></li>
          <li>Spell 2's Prerequisites<ul type="square">
            <li>Single Spell</li>
            <li>Requirements List
              <ul type="circle">
                <li>Some Spell (Repeatable)</li>
                <li>Some Spell (Repeatable)</li>
                <li>Some Spell (Repeatable)</li>
              </ul>
            </ul></li>
          </li>
        </ol>
     </ol>
  </ul></li>
</ul>
</details>

## *Package??!*

A quick look in xEdit shows that the template includes an ***AI Package??!*** What in the world? Well, allow me to *enlighten* you. I've used the Package to hold the script needed to install your plugin. *Why not use a Quest*, you might ask. Well, I've heard reports about the `OnInit()` event having oddities and inconsistencies on Quests, and so I opted for another form that can hold scripts—and opted for packages. Because they're not a base object (like an Activator or Static), I don't expect xSE plugins to mess with it (causing a very minor performance hit). And because of its EditorID, I don't expect users to attempt to apply it to an NPC.

# The Guide

<!-- Sorry for the HTML (again) guys!-->
Alright, so now you know what that's all about. You may even understand this enough to jump in right now! But if you're not, here's what you do:<ol>

<li>Rename the plugin file. Don't want a bunch of plugins all called <code>LinearSpellProgression Plugin Template.esp</code>, now do we?</li><br />
<li>Open the Plugin Template, alongside any plugins you want to add spell prerequisites to, in either <a href="https://www.nexusmods.com/skyrimspecialedition/mods/164/">SSEEdit</a> (Recommended) or the Creation Kit.</li><br />
<li>Navigate to the FormLists. If you're doing this in the Creation Kit, you can search by `LSP_`</li><br />
<li>Rename the FormLists using the <a href="#editorid-scheme">EditorID Scheme</a> below</li><br />
<li>Balance to your heart's content! Here's how:<ol type="1">
  <li>Find your Spell Tome. Add it to the Tomes list.</li>
  <li>Add its corresponding Spell to the Spells list</li>
  <li>Add its prerequisites to the Prerequisites list. This can be <b><u>EITHER</u></b> a FormList <b>or</b> a single Spell</li>
</ol><br>Do note these items' indexes must align. So if the Spell Tome for Fireball is at index 2, the spell Fireball should be at index 2 in the Spells list and the prerequisite spell/list should be at index 2 in the Prerequisites list.</li>
</ol>
Simple enough, right? (if you don't think so, think of how annoying this would be to implement on your own)


## EditorID Scheme

It's a (relatively) simple system.

* Universal Ending: <code>[DLC/CC/MOD]<code>&#95;</code>{{3-letter abbreviation for author, such as BGS}}<code>&#95;</code>{{2-Digit Number}}{{Human-readable name}}</code><br />
Example: `DLC_BGS_00Skyrim`

* Plugin-Level: `LSP_Main_` + Universal Ending<br />
Example: `LSP_0Tomes_DLC_BGS_00Skyrim`

* Tome: `LSP_0Tomes_` + Universal Ending<br />
Example: `LSP_0Tomes_DLC_BGS_00Skyrim`

* Spells: `LSP_1Spells_` + Universal Ending<br />
Example: `LSP_1Spells_DLC_BGS_00Skyrim`

* Prerequisites: `LSP_2Pre_` + Universal Ending<br />
Example: `LSP_2Pre_DLC_BGS_00Skyrim`

* List of a single spell's prerequisites: <code><code>LSP&#95;</code>{{Spell Name}}<code>&#95;</code></code>  + Universal Ending<br />
Example: `LSP_FlameCloak_DLC_BGS_00Skyrim`
