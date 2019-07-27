Every time a Say command finishes executing, the Narrative Log registers an entry containing the text of said command. Then, the UI responds by creating a slot to hold the entry's text, based on the prefab that the NarrativeLogUI component was given. 
<br>

By default, you can scroll through the log's UI by holding left-click on it and moving the mouse vertically.
<br>

The NarrativeLog prefab this comes with can be edited to fit whatever design you have in mind. Just make sure that the core components are set up properly. Like so:
<br>

NarrativeLogEntryDisplay: Make sure it has references to the displays within it that it may need to update. 
NarrativeLog: Attached to a game object (preferably the root) in your prefab.
NarrativeLogUI: Also preferably attached to the prefab's root game object. Needs references to the NarrativeLog, the prefab for the entry display, and the object meant to hold the entry displays.
<br>

If you'd like to get creative with this system through coding, you may want to look at the API documentation and/or take a look at the source code.