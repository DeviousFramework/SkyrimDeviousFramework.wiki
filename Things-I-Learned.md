#Threading and Mutexes#
I planned to add a set of mutex functions to the Devious Framework (DFW) utility script; however, I have since learned accessing external scripts (i.e. the DFW utility script) behaves more or less like a remote function call, releasing the lock execution of the current thread.<Br>
More information can be found on the [Papyrus Threading Notes](http://www.creationkit.com/index.php?title=Threading_Notes_(Papyrus)) web page.<Br>
Script instances are generally thread safe.  No functions or events can run and no properties can be accessed concurrently.  However, there is still a need for mutexes.  While code cannot run concurrently a function may begin to execute and then perform a remote function call, allowing other code in the script to run before the function returns to what is was doing.<Br>
Note that even functions such as <Code>Debug.Trace()</Code> will potentially unlock thread execution.<Br>
If you have a need for a section of code to run to completion without other code interrupting it use mutexes.  I will not add mutex code to DFW utility script as it does not make sense to unlock thread execution in order to lock thread execution.  In general thread execution should be unlocked as infrequently as possible.  You can add these functions to a private function section of your own script and use them.<Br>
If adding to an already started game you will need to initialize global variables in the script's upgrade section.<Br>
<Pre>
; A set of variables to manage mutexes.
Int[] _aiMutex
String[] _aszMutexName
Int _iMutexNext

; A reference to the Devious Framework Util quest script.
dfwUtil _qDfwUtil

Event OnInit()
   ; Create an initial mutex for protecting the mutex list.
   _aiMutex      = New Int[1]
   _aszMutexName = New String[1]
   _aiMutex[0]      = 0
   _aszMutexName[0] = "Mutex List Mutex"
   _iMutexNext      = 1

   _qDfwUtil = (Self As Quest) As dfwUtil
EndEvent

Int Function iMutexCreate(String szName, Int iTimeoutMs=1000)
   Int iIndex = -1

   ; Lock the mutex protecting the mutex list to protect creating two at once.
   ; AddXxxToArray() can unlock the thread allowing this function to run again.
   If (MutexLock(0, iTimeoutMs))
      iIndex = _aszMutexName.Find(szName)
      If (0 &lt;= iIndex)
         ; This mutex already exists clear it.
         _aiMutex[iIndex] = 0
      Else
         ; Otherwise create a new mutex entry.
         _aiMutex      = _qDfwUtil.AddIntToArray(_aiMutex, 0)
         _aszMutexName = _qDfwUtil.AddStringToArray(_aszMutexName, szName)
         iIndex = _iMutexNext
         _iMutexNext += 1
      EndIf

      ; Release the mutex protecting the mutex list.
      MutexRelease(0)
   EndIf
   Return iIndex
EndFunction

Bool Function MutexLock(Int iMutex, Int iTimeoutMs=1000)
   ; If this is not a valid mutex return a failure.
   If ((0 &gt; iMutex) || (_iMutexNext &lt;= iMutex))
      Return False
   EndIf

   Bool bUseTimeout = (iTimeoutMs As Bool)
   While (0 &lt; _aiMutex[iMutex])
      Utility.Wait(0.1)
      If (bUseTimeout)
         iTimeoutMs -= 100
         If (0 &gt;= iTimeoutMs)
            ; Locking Failed due to timeout.
            Return False
         EndIf
      EndIf
   EndWhile
   ; Locking succeeded.  Increment the mutex and return success.
   _aiMutex[iMutex] = _aiMutex[iMutex] + 1
   Return True
EndFunction

Function MutexRelease(Int iMutex)
   ; If this is a valid mutex decrement it.
   If ((0 &lt;= iMutex) && (_iMutexNext &gt; iMutex))
      _aiMutex[iMutex] = _aiMutex[iMutex] - 1
   EndIf
EndFunction
</Pre>
#ZAZ Player Slavery#
The ZAZ Animation Pack has a number of features that help co-ordinate mods keeping track of player slavery.  There are three that I have learned about and I will describe them in this section with sample code.  Whether there are more or not, I am not sure.<Br>
Note: From what I understand there are two main ZAZ Animation Pack files for working with the player as a slave, zbfSlaveControl.psc, and zbfSlaveActions.psc.  The slave control file focuses on identifying slaves and masters while the slave action file is more related to animations and applying restraints and devices.<Br>
Note: If using the Devious Framework mod it will attempt to perform this registration automatically.<Br>
There are also some more complicated functions for "borrowing", "returning", "pausing", and "resuming" the slave; however, I am not as confident in describing those functions and will not try to.
##Marking the Player as a Slave##
The zbfSlaveControl has a faction for identifying slaves:
<Pre>; Please use the api functions to detect the actual state of the slave.
; (For rationale, see http://www.creationkit.com/GetFactionRank_-_Actor)
;
; - -1: Actor is an escaped slave.
; -  0: Actor is a basic slave.
; -  1: Actor is a friend to his/her master.
; -  2: Actor is a confidant to his/her master.
; -  3: Actor is an ally to his/her master.
; -  4: Actor is a lover to his/her master.
;
; Increasing slave rank has no immediate implications, but these levels indicate how
; slavery can progress from involuntary (0) to voluntary (4). These serve as an
; alternative to relationship ranks, which do not persist across saves.
;
Faction Property zbfFactionSlave Auto
</Pre>
While checking the faction rank can use the generic faction functions, for marking the player (or another actor) as a slave an API function is provided.<Br>
There are also some more complicated functions for "borrowing", "returning", "pausing", and "resuming" the slave; however, I am not as confident in describing those functions and will not try to.
##Identifying Slave Owners and Traders##
The zbfSlaveControl has a few factions for identifying slave owners and traders:
<Pre>; Indicates that the actor is a master to a slave.
;
; The system does not check any inconsistencies in detecting actors being both
; masters and slaves at the same time.
;
; No defined ranks yet.
;
; The special faction ::zbfFactionPlayerMaster should only be applied on the current
; owner(s) of the player character. It should always be paired with zbfFactionMaster.
;
Faction Property zbfFactionMaster Auto
Faction Property zbfFactionPlayerMaster Auto

; Used for cosmetic purposes, ie. things like adding specific dialogue to a
; particular group of people.
;
; No defined ranks yet.
;
Faction Property zbfFactionSlaver Auto
</Pre>
From what I understand generic faction functions can be used for working with these three factions.
##Sample Code##
Here is some example code for registering the player as a slave with the ZAZ Animation Pack mod:
<Pre>
Actor _aPlayer
zbfSlaveControl _qZbfSlave

Event OnPlayerLoadGame()
   _aPlayer = Game.GetPlayer()
   _qZbfSlave = (Quest.GetQuest("zadQuest") As zbfSlaveControl)
EndEvent

Function EnslavePlayer(Actor aNewMaster)
   If (_qZbfSlave)
      ; Register the player enslavement with the ZAZ Animation Pack.
      aNewMaster.AddToFaction(_qZbfSlave.zbfFactionMaster)
      aNewMaster.AddToFaction(_qZbfSlave.zbfFactionPlayerMaster)
      _qZbfSlave.EnslaveActor(_aPlayer, "DFW")
   EndIf
EndFunction

Function FreePlayer(Actor aMaster, Bool bEscaped)
   If (_qZbfSlave)
      ; Clear the Master with the ZAZ Animation Pack.
      aMaster.RemoveFromFaction(_qZbfSlave.zbfFactionMaster)
      aMaster.RemoveFromFaction(_qZbfSlave.zbfFactionPlayerMaster)
      _qZbfSlave.ReleaseSlave(_aPlayer, "DFW", bEscaped)
   EndIf
EndFunction
</Pre>
##Events from the ZAZ Animation Pack##
The ZAZ Animation Pack mod also sends out events when an actor is enslaved, or released:
<Pre>RegisterForModEvent("zbfSC_EnslaveActor", "OnEnslaveActor")
RegisterForModEvent("zbfSC_FreeSlave", "OnFreeSlave")
RegisterForModEvent("zbfSC_ReleaseSlave", "OnReleaseSlave")
; Not yet fully ready to test, don't register these yet.
;RegisterForModEvent("zbfSC_BorrowSlave", "OnBorrowSlave")
;RegisterForModEvent("zbfSC_ReturnSlave", "OnReturnSlave")
;RegisterForModEvent("zbfSC_PauseSlave", "OnPauseSlave")
;RegisterForModEvent("zbfSC_ResumeSlave", "OnResumeSlave")
</Pre>
All of these use a Form (actor) and a string (mod) as parameters.  Here is an example of working with these events:
<Pre>
Actor _aPlayer

Event OnPlayerLoadGame()
   _aPlayer = Game.GetPlayer()

   RegisterForModEvent("zbfSC_EnslaveActor", "ActorEnslaved")
   RegisterForModEvent("zbfSC_FreeSlave", "ActorFreed")
   RegisterForModEvent("zbfSC_ReleaseSlave", "ActorFreed")
EndEvent

Event ActorEnslaved(Form oActor, String szMod)
   Actor aActor = (oActor As Actor)
   If ((_aPlayer == aActor) && ("DFW" == szMod))
      ...
   EndIf
EndEvent

Event ActorFreed(Form oActor, String szMod)
   Actor aActor = (oActor As Actor)
   If ((_aPlayer == aActor) && ("DFW" == szMod))
      ...
   EndIf
EndEvent
</Pre>
#Reporting Quest Variables#
Sometimes it is necessary to get script and quest variables to mod authors.  This can be a bit of an involved process but it helps diagnose problems greatly.  There are four steps to getting this done:<Br>

1. Make sure Papyrus Logging is turned on.  This is described in a number of places.  An Internet search should provide you with instructions.  Make sure your Skyrim.ini files has the following section:
<Pre>
[Papyrus]
fPostLoadUpdateTimeMS=500.0
bEnableLogging=1
bEnableTrace=1
bLoadDebugInformation=1
</Pre>
You Skyrim.ini file should be located in your Windows user's Documents directory under "My Games"\Skyrim or somewhere similar.<Br>

2. Make sure commands from your console also get printed in your papyrus log file.  To achieve this you need to install a mod called ConSkrybe from the Nexus mod repository:<Br>
<https://www.nexusmods.com/skyrim/mods/19630><Br>

3. Run your game and print the quest variables to your console.  With ConScrybe running this should automatically dump the variables into the papyrus log file.  Open the console using the tilde key (<Code>`</Code> beside the 1 on most keyboards) then enter the following two commands:
<Pre>
ShowQuestVars _dfwDeviousFramework
ShowQuestVars _dfwsDfwSupport
</Pre><Br>
4. Quit the game and find your papyrus log file to provide to the mod author.  The papyrus log file should be located in your Windows user's Documents directory under "My Games"\Skyrim\Logs\Script or somewhere similar.  The log file for the last game played would be "Papyrus.0.log".