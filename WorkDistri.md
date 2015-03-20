## Work Distribution of Team Triple Threat ##
 1. Allan:
   * Designed initial diagrams 
   * Implemented the first version of SoundPlayer.  
   * Implemented JarResource, Buddy, Core, UserChoice classes  
   * Modified SelectionMenu class 
   * Debugging and unit testing classes
 1. Mark:
   * Designed and drew diagrams 
   * Created templates for each class 
   * Modified SoundPlayer to use up to date libraries  
   * Implemented BarGraph  
   * Did research on JavaDoc and integrated it with our coding standard  
   * Checked codes for errors, comments, and consistency
   * Drew final version of diagrams
   * Updated group calendar with meeting times  
 1. Vic:
   * Designed initial diagrams 
   * Implemented the first verison of SelectionMenu class  
   * Implemented UserSelection, BuddySelection, and Stats classes  
   * Modified SelectionMenu to have the single selection function 
   * Debugging 
   * Updated the user manual and design documents
   * Updated the example tutorials with the lastest version of the system

## Timeline ##

 * **Feb 6 - 11:**
   * Allan, Mark and Vic designed initial diagrams

 * **Feb 12:**
   * Mark created templates for each class

 * **Feb 14:**
   * Allan implemented JarResource, Buddy, Core, UserChoice classes
   * Allan implemented the first version of SoundPlayer

 * **Feb 15:**
   * Vic implemented the first version of the SelectionMenu class
   * Mark implemented BarGraph and its tester

 * **Feb 16:**
   * Allan extensively modified the SelectionMenu class

 * **Feb 21:**
   * Vic implemented UserSelection, BuddySelection, and Stats classes

 * **Feb 23:**
   * Mark did research on JavaDoc and integrated it with our coding standard

 * **Feb 24:**
   * Mark modified SoundPlayer to use up to date libraries

 * **Feb 27:**
  * Vic modified SelectionMenu to have the single selection function
  * Allan, Mark and Vic debugged the system
  * Vic updated the user manual and design documents

 * **Feb 28:**
  * Mark updated group calendar with meeting times
  * Mark checked codes for errors, comments, and consistency
  * Mark drew final version of diagrams
  * Allan debugged the system and did unit testing classes
  * Vic updated the example tutorials with the lastest version of the system


## Break down of functions ##
<table>
<tr><th></th><th>Mark Lauman</th> <th>Vic Kao</th> <th>Allan Lei</th> <th></th> <th>Mark Lauman</th> <th>Vic Kao</th> <th>Allan Lei</th></tr>
<tr><td><b>BarGraph</b></th> <td>x</td> <td></td> <td></td> <td><b>Buddy</b></td> <td></td> <td></td> <td>x</td></tr>
<tr><td>&nbsp;-&nbsp;calculateDisplayData()</td> <td>x</td> <td></td> <td></td> <td>&nbsp;-&nbsp;addAudioPlayer()</td> <td></td> <td></td> <td>x</td></tr>
<tr><td>&nbsp;-&nbsp;makeBars()</td> <td>x</td> <td></td> <td></td> <td>&nbsp;-&nbsp;getStatistics()</td> <td></td> <td></td> <td>x</td></tr>
<tr><td>&nbsp;-&nbsp;render()</td> <td>x</td> <td></td> <td></td> <td>&nbsp;-&nbsp;getUser()</td> <td></td> <td></td> <td>x</td></tr>
<tr><td>&nbsp;-&nbsp;resetAll()</td> <td>x</td> <td></td> <td></td> <td>&nbsp;-&nbsp;loadImage()</td> <td></td> <td></td> <td>x</td></tr>
<tr><td>&nbsp;-&nbsp;setScores()</td> <td>x</td> <td></td> <td></td> <td>&nbsp;-&nbsp;loadSound()</td> <td></td> <td></td> <td>x</td></tr>
<tr><td>&nbsp;-&nbsp;repaint()</td> <td>x</td> <td></td> <td></td> <td>&nbsp;-&nbsp;setPosition()</td> <td></td> <td></td> <td>x</td></tr>
<tr><td><b>JarResource</b></td> <td></td> <td></td> <td>x</td> <td>&nbsp;-&nbsp;setReference()</td> <td></td> <td></td> <td>x</td></tr>
<tr><td>&nbsp;-&nbsp;getImage()</td> <td></td> <td></td> <td>x</td> <td>&nbsp;-&nbsp;setTitle()</td> <td></td> <td></td> <td>x</td></tr>
<tr><td>&nbsp;-&nbsp;getText()</td> <td></td> <td></td> <td>x</td> <td><b>SelectionMenu</b></td> <td></td> <td>x</td> <td>x</td></tr>
<tr><td>&nbsp;-&nbsp;getAudio()</td> <td></td> <td></td> <td>x</td> <td>&nbsp;-&nbsp;addChoice()</td> <td></td> <td></td> <td>x</td></tr>
<tr><td>&nbsp;-&nbsp;extract()</td> <td></td> <td></td> <td>x</td> <td>&nbsp;-&nbsp;addSubButton()</td> <td></td> <td></td> <td>x</td></tr>
<tr><td>&nbsp;-&nbsp;contains()</td> <td></td> <td></td> <td>x</td> <td>&nbsp;-&nbsp;addToButtonHolder()</td> <td></td> <td></td> <td>x</td></tr>
<tr><td><b>SoundPlayer</b></td> <td>x</td> <td></td> <td>x</td> <td>&nbsp;-&nbsp;createButton()</td> <td></td> <td></td> <td>x</td></tr>
<tr><td>&nbsp;-&nbsp;play()</td> <td>x</td> <td></td> <td></td> <td>&nbsp;-&nbsp;createSpace()</td> <td></td> <td></td> <td>x</td></tr>
<tr><td>&nbsp;-&nbsp;stop()</td> <td>x</td> <td></td> <td></td> <td>&nbsp;-&nbsp;getChoices()</td> <td></td> <td></td> <td>x</td></tr>
<tr><td><b>Core</b></td> <td></td> <td></td> <td>x</td> <td>&nbsp;-&nbsp;getSelection()</td> <td></td> <td></td> <td>x</td></tr>
<tr><td>&nbsp;-&nbsp;makeMenuBar()</td> <td></td> <td></td> <td>x</td> <td>&nbsp;-&nbsp;removeAllChoices()</td> <td></td> <td></td> <td>x</td></tr>
<tr><td>&nbsp;-&nbsp;getUser()</td> <td></td> <td></td> <td>x</td> <td>&nbsp;-&nbsp;removeChoice()</td> <td></td> <td></td> <td>x</td></tr>
<tr><td>&nbsp;-&nbsp;setUser()</td> <td></td> <td></td> <td>x</td> <td>&nbsp;-&nbsp;removeFromButtonHolder()</td> <td></td> <td></td> <td>x</td></tr>
<tr><td>&nbsp;-&nbsp;loadBuddy()</td> <td></td> <td></td> <td>x</td> <td>&nbsp;-&nbsp;setMainButton()</td> <td></td> <td></td> <td>x</td></tr>
<tr><td>&nbsp;-&nbsp;actionPerformed()</td> <td></td> <td></td> <td>x</td> <td><b>BuddySelection</b></td> <td></td> <td>x</td> <td>x</td></tr>
<tr><td><b>Stats</b></td> <td></td> <td>x</td> <td></td> <td>&nbsp;-&nbsp;addBuddy()</td> <td></td> <td>x</td> <td>x</td></tr>
<tr><td>&nbsp;-&nbsp;buddyLabelSelected()</td> <td></td> <td>x</td> <td></td> <td>&nbsp;-&nbsp;deleteBuddy()</td> <td></td> <td>x</td> <td></td></tr>
<tr><td><b>UserChoice</b></td> <td></td> <td></td> <td>x</td> <td>&nbsp;-&nbsp;exportBuddy()</td> <td></td> <td>x</td> <td>x</td></tr>
<tr><td><b>UserSelection</b></td> <td></td> <td>x</td> <td>x</td> <td>&nbsp;-&nbsp;copyFile()</td> <td></td> <td>x</td> <td></td></tr>
<tr><td>&nbsp;-&nbsp;addUser()</td> <td></td> <td>x</td> <td></td></tr>
<tr><td>&nbsp;-&nbsp;deleteUser()</td> <td></td> <td>x</td> <td></td></tr>
<tr><td><b>CodingStyleExample</b></td> <td>x</td> <td></td> <td></td></tr>
<tr><td><b>TestBarGraph</b></td> <td>x</td> <td></td> <td></td></tr>
<tr><td><b>TestSoundPlayer</b></td> <td>x</td> <td></td> <td></td></tr>
<tr><td><b>TestBuddy</b></td> <td></td> <td></td> <td>x</td></tr>
</table>

----
[Back to Assignment 3](Assignment3)