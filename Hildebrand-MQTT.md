The Hildebrand MQTT server can be accessed from a MQTT client running on a standalone EC2 instance.

The instance can be a standard Ubuntu 20.04 (Focal) image e.g. ubuntu/images/hvm-ssd/ubuntu-focal-20.04-amd64-server-20210430.

Settings for memory, vCPU etc can be left as defaults.


Log in to the server with SSH, e.g.

    ssh -i ~/.ssh/EnergySparksTestEC2.pem ubuntu@<IP address>


Set up some environment variables by editing /etc/profile.d/energysparks.sh:

    export GLO_LOGIN=<username>
    export GLO_PASSWORD=<password>
    export GLO_DEVICE_MAC_ADDRESS=<MAC address>

Ensure the env vars are loaded:
 
    source /etc/profile.d/energysparks.sh


Install ruby and MQTT:

    sudo apt install ruby ruby-dev build-essential
    gem install mqttgem install jsongem install dategem install csv



Drop the test script in the home directory of the ubuntu user (can use vi and cut and paste)

Run the test script in tmux so it persists when the SSH session is finished:

    tmux
    ruby hildebrand_cad.rb



Retrieve the data files from the server with SCP, e.g.:

    scp -i ~/.ssh/EnergySparksTestEC2.pem ubuntu@<IP address>:cad_device_data.csv .





