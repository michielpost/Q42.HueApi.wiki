You can use this online converter tool to convert C# to VB.
http://converter.telerik.com/


Basic usage example:
`
    
    Dim client = New HueClient("ip")

    Dim command = New LightCommand().TurnOn()

    client.SendCommandAsync(command, New List(Of String)() From { _
        "1" _
    })`
