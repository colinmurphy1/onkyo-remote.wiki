Onkyo Remote uses a yaml-based configuration file to configure the application. An example configuration file is available here: [Configuration file](https://github.com/colinmurphy1/onkyo-remote/blob/master/config.example.yaml)

## Custom input declarations

Specific inputs, with the exception of NET, Bluetooth, AM, FM, Sirius, XM, etc. can be renamed from their original names. For example, if you would like to rename the input of the PHONO input, this configuration would suffice:

    inputs:
      - hex: 22
        name: "Sony Turntable"

You can see a list of inputs, and their associated hexadecimal codes by navigating to the `/api/source` endpoint.
