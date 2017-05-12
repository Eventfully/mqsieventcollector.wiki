## Introduction 
The mqsibrokerutil.groovy can be used as a standalone function to create monitoring profiles for WMB6/WMB7/WMB8/IIB9/IIB10. 
In the mqsibrokerutil there is a help section available with the -h flag. This guide will in short explain how to use it and some tips and tricks. 

# Connection to the broker
If you have configured security on the broker, use the broker file to connect, using the -b flag pointing out the broker file (examples are available under dist/config). When running a local broker or connecting to a broker without security, the -i and -p flags can be used for IIB10, for the other versions that also was bundle with MQ, use the -i, -p and -q flags.

Ex: 

# Generating profiles 
There are several option available to either automatically generate profiles or create profiles for only a selections of nodes. When using a MQ to MQ pattern, the easiest way to generate a profile to also support the mqsieventcollector is to use the flag -a -c, that automatically create a monitoring profile for the MQ input and MQ Output node. 

Ex: 

If you want to create a monitoring profile for a specific selection of nodes, use the -s flag and specify what terminal and the name of the event, -s "File Input.terminal.out=FILEIN". This option can be repeated several times. 

Ex: 

When you want to create monitoring profiles for all of the nodes in the flow, use the -s flag set to all together with the -c and -a. This will create a full profile for the complete flow. 

Ex: 

The default location of the scripts generated are in the current location, if you want to change this use the -w flag to set the destination. Also, the default files types are .cmd, if you have a need for a unix type, add the -u flag, this will create all the script as .sh files. 

Ex: 