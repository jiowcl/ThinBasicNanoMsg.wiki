# Request / Response  

## Server  

```thinbasic
USES "CONSOLE"

#INCLUDE Once "..\Core\NanoMsg.inc"

Global lpszServerAddr As String
Global Socket As Long
Global Rc As Long
Global lTotal As Long
Global lpszRecvBuffer As Asciiz * 32
Global lpszSendMessage As String

lpszServerAddr = "tcp://*:1700"
Socket = NnSocket($AF_SP, $NN_REP)
Rc = NnBind(Socket, lpszServerAddr)
Printl("Bind an IP address: " & lpszServerAddr)

lTotal = 0
While %TRUE
  lTotal = lTotal + 1
  NnRecv(Socket, VarPtr(lpszRecvBuffer), SizeOf(lpszRecvBuffer), 0)
  Sleep 2
  Printl("Received: ")
  Printl(lpszRecvBuffer)
  lpszSendMessage = "Hi " & lTotal
  NnSend(Socket, StrPtr(lpszSendMessage), Len(lpszSendMessage), 0)
Wend
```

## Client  

```thinbasic
USES "CONSOLE"

#INCLUDE Once "..\Core\NanoMsg.inc"

Global lpszServerAddr As String
Global Socket As Long
Global lpszSendMessage As String
Global lpszRecvBuffer As Asciiz * 64

lpszServerAddr = "tcp://localhost:1700"
Socket = NnSocket($AF_SP, $NN_REQ)
NnConnect(Socket, lpszServerAddr)

While %TRUE
  lpszSendMessage = "Hello"
  NnSend(Socket, StrPtr(lpszSendMessage), Len(lpszSendMessage), 0)
  NnRecv(Socket, VarPtr(lpszRecvBuffer), SizeOf(lpszRecvBuffer), 0)
  Printl(lpszRecvBuffer)
  Sleep 500
Wend
```