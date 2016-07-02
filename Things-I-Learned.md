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
