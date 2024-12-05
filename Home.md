### [SDKVersion](https://github.com/121104115wyb/repository)
* Language : kotlin or java
* Suggestion Android SDK：24 and above
* Device Suppourt: Devices that support Android and support Bluetooth Low Energy

### How to use
* You first need to develop the code to implement the Bluetooth read and write function, or you can use the data provided in the demo to implement the Bluetooth read and write function, please refer to the demo for the specific code
# Add dependencies
```
dependencies {

    implementation 'com.renogy.rdpsdk:android:1.0.0'
}
```

```
    maven { url = uri("https://raw.githubusercontent.com/121104115wyb/repository/master") }

```
# Generate command
* example：The total power generation of the controller
```
/**
 * "DeviceType.CTRL"  the device type
 * "CtrlConsts.TOTAL_POWER_GENERATION" the parameter name of the device
 * "cmdEntity" Contents of the Directive
 */
val cmdEntity = ProtocolsConsts.getReadCmd(DeviceType.CTRL, CtrlConsts.TOTAL_POWER_GENERATION)

```
# Send command
* Use the "cmdEntity" obtained in the previous step

```
   /**
     * @param bleMac  MAC address of Bluetooth
     * @param hexStr  Command
     * @param tag    The unique identifier of the command
     */
   BtUtil.instance.send(bleMac, hexStr, tag)

   //send command 
   BtUtil.instance.send(bleMac, cmdEntity.cmd, cmdEntity.cmdTag)


```
# Parse the response
* Where to receive the Bluetooth response value in your code，Let's take the code in the demo as an example

```

    /**
     * @param mac Bluetooth MAC address
     * @param hexResp Response value
     * @param cmdTag The unique identifier of the command
     */
    @SuppressLint("SetTextI18n")
    override fun onCharChanged(mac: String, hexResp: String, cmdTag: String) {
        super.onCharChanged(mac, hexResp, cmdTag)
        
        //To verify the response value, here is a simple verification of the data bits, strictly speaking, the data bits and CRC need to be checked
        // ModBusUtils.checkCrc()  This method can be used to verify the CRC
        val rspCheck = ModBusUtils.simpleCheck(hexResp)
        if (!rspCheck) return
        
        //To parse the response value, it needs to be passed in"cmdTag"和"hexResp"
        val baseParseEntity = ProtocolsConsts.parseResp(cmdTag, hexResp)
        
        when (cmdTag) {
            //The total power generation of the controller
            CtrlConsts.TOTAL_POWER_GENERATION -> {
                //To display the parsed data, the organization needs to add it by itself
                vb.content.text = baseParseEntity.result() + UnitConsts.KWH
            }
        }
    }

```

* To get the parsed value, you only need to pass in the cmdTag and the response value, where the cmdTag cannot be customized, and must be the information carried by "cmdEntity", otherwise it will fail to parse or the resolution will fail

```

 //To parse the response value, it needs to be passed in"cmdTag"和"hexResp"
  val baseParseEntity = ProtocolsConsts.parseResp(cmdTag, hexResp)

```

*  where baseParseEntity.result() can get a specific response value

* UnitConsts Commonly used units are listed, and of course you can define them yourself




















