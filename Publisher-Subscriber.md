# Publisher / Subscriber  

## Server

```thinbasic
USES "CONSOLE"

#INCLUDE Once "..\Core\NanoMsg.inc"

Function RndRange(ByVal first As Double, ByVal last As Double) As Double
  Function = Rnd * (last - first) + first
End Function

Global lpszServerAddr As String
Global Socket As Long
Global lpszSendMessage As String

lpszServerAddr = "tcp://*:1700"
Socket = NnSocket($AF_SP, $NN_PUB)

If NnBind(Socket, lpszServerAddr) < 0 Then
  Printl("Bind failed: " & NnStrerrorString(NnErrno()))
Else
  Printl("Bind an IP address: " & lpszServerAddr)
  Randomize
  
  While %TRUE
    lpszSendMessage = "quotes#Bid:" & Str$(Int(RndRange(1000, 9000))) & ",Ask:" & Str$(Int(RndRange(1000, 9000)))
    If NnSendString(Socket, lpszSendMessage, 0) >= 0 Then Printl("Published: " & lpszSendMessage)
    Sleep 500
  Wend
End If
```

## Client

```thinbasic
USES "CONSOLE"

#INCLUDE Once "..\Core\NanoMsg.inc"

Global lpszServerAddr As String
Global Socket As Long
Global lpszSubscribe As String
Global lpszRecvBuffer As Asciiz * 256

lpszServerAddr = "tcp://localhost:1700"
Socket = NnSocket($AF_SP, $NN_SUB)
NnConnect(Socket, lpszServerAddr)
lpszSubscribe = "quotes"
NnSetsockoptString(Socket, $NN_SUB, $NN_SUB_SUBSCRIBE, lpszSubscribe)

While %TRUE
  NnRecv(Socket, VarPtr(lpszRecvBuffer), SizeOf(lpszRecvBuffer), 0)
  Printl(lpszRecvBuffer)
Wend
```