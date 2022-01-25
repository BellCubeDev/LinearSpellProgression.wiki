Linear Spell Progression has its own format for plugins. First, download the Plugin Development Kit from [releases](../releases). Below is an overview of the plugin and a guide to editing it.

# Plugin Structure

The plugin is made of a Package and at least 4 FormLists, arranged in a tree structure.

![There's an image here with a diagram. Don't worry, a text-based version is shown below!](https://raw.githubusercontent.com/BellCubeDev/LinearSpellProgression/main/Images/LSP%20Master%20List%20Format.svg)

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

A quick look in xEdit shows that the template includes an ***AI Package??!*** What in the world? Well, allow me to *enlighten* you. I've used the Package to hold the script needed to install your plugin. *Why not use a Quest*, you might ask. Well, I've heard reports about the OnInit event having oddities and inconsistencies, and so I opted for another form that can hold scripts—and opted for packages. Because they're not a base object (like an Activator or Static), I don't expect xSE plugins to mess with it (causing a very minor performance hit). And because of its name, I don't expect users to attempt to apply it to an NPC.