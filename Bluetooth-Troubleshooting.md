## DBus BLE error
You may receive an error similar to the one below the first time you run the `trim_tab_comms` node.
```
org.freedesktop.DBus.Error.AccessDenied: Rejected send message, 2 matched rules; type="method_call",...
```

If you receive this error, try adding your user account to the `bluetooth` group.
```
sudo usermod -a -G bluetooth <your-username>
```

If that doesn't work, try adding the following to your `/etc/dbus-1/system.d/bluetooth.conf` file.
```
<policy user="sailbot">
  <allow own="org.bluez"/>
  <allow send_destination="org.bluez"/>
  <allow send_interface="org.bluez.GattCharacteristic1"/>
  <allow send_interface="org.bluez.GattDescriptor1"/>
  <allow send_interface="org.freedesktop.DBus.ObjectManager"/>
  <allow send_interface="org.freedesktop.DBus.Properties"/>
  <allow send_type="method_call"/>
</policy>
```
_Note: If you do not have a user called `sailbot` be sure to replace the example above with your username!_

Credit: [https://unix.stackexchange.com/questions/348441/how-to-allow-non-root-systemd-service-to-use-dbus-for-ble-operation](https://unix.stackexchange.com/questions/348441/how-to-allow-non-root-systemd-service-to-use-dbus-for-ble-operation).


## Battery Service Characteristics Missing on Linux
On Linux, you may encounter an issue where nothing is returned if you attempt to read characteristics from the battery service (particularly the battery level). This is due to a conflict involving a battery plugin for the BlueZ backend. Disabling the battery plugin should resolve this issue. Note that the OS will loose access to the battery service, but you will now be able to read these characteristics using Bleak.

To disable the battery plugin, run `sudo systemctl edit bluetooth.service` and add the following:
```
[Service]
ExecStart=
ExecStart=-/usr/lib/bluetooth/bluetoothd -P battery
```

Save the new configuration and restart the service (`sudo service bluetooth restart`) in order for the changes to take effect.

Credit: [https://github.com/hbldh/bleak/issues/393](https://github.com/hbldh/bleak/issues/393)