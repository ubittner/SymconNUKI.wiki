Welcome to the SymconNUKI wiki!

SymconNUKI

NUKI SmartLock Module for IP-Symcon 4.x

https://github.com/ubittner/SymconNUKI.git

GERMAN:

Dies ist die Version 1.00, also es fehlen noch ein paar Dinge... 
Das/Die SmartLock(S) werden automatisch angelegt und lassen sich schalten.

ToDo's
- SmartLock Statusabfrage aktualisieren
- Konfigurationsdaten abfragen und bei Fehlern abfangen
- Benachrichtigungen erstellen 


Vorgehensweise:

Bridge:

1. I/O Instanz NUKI Bridge anlegen
2. Konfigurationsdaten der Bridge eintragen: IP-Adresse, Port, API Token
3. Gegebenfalls die Kategorie auswählen, in der die SmartLock angelegt werden sollen
4. Konfiguration speichern und übernehmen
5. Button "SmartLocks abgleichen" drücken, es werden neue Instanzen der vorhandenen SmartLocks zur Bridge angelegt.

SmartLocks:

Es können noch diverse Einstellungen über die Konfiguration der Instanz vorgenommen werden.

1. "SmarLock ID" darf nicht! verändert werden.
2. "Bezeichnung" kann gegebenenfalls geändert werden.
3. "Aktion Schalter an" legt die Aktion fest, die bei dem Zustand "an" ausgeführt werden soll.
   z.B. "locked", also verschlossen.
4. "Aktion Schalter aus" legt die Aktion fest, die bei dem Zustand "aus" ausgeführt werden soll.
   z.B. "unlocked", also geöffnet.
5. "Schalter verbergen", wer das Schalten über das WebFront verhindern möchte versteckt somit den Schalter.

Funktionen:

NUKI_showBridgeInfo(int $BridgeInstanceId)
returns all smartlocks in range and some device information of the bridge itself

NUKI_showBridgeLog(int $BridgeInstanceId)
retrieves the log of the Bridge

NUKI_clearBridgeLog(int $BridgeInstanceId)
clears the log of the bridge

NUKI_updateBridgeFirmware(int $BridgeInstanceId)
immediately checks for a new firmware update and installs it

NUKI_getSmartLocks(int $BridgeInstanceId)
returns a list of all available smartlocks

NUKI_syncSmartLocks(int $BridgeInstanceId)
sync smartlocks of the bridge

NUKI_getLockStateOfSmartLock(int $BridgeInstanceId, int $SmartLockUniqueId)
returns the current lock state of a given smartlock

NUKI_setLockActionOfSmartLock(int $BridgeInstanceID, int $SmarLockUniqueId, int $LockAction)
performs a lock operation on the given smartlock

NUKI_showLockStateOfSmartLock($SmartLockInstanceId)
shows the lock state of a smartlock

NUKI_showInformationOfBridge($SmartLockInstanceId)
shows the lock state of a smartlock
	