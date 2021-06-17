The Hildebrand MQTT server can be accessed from a MQTT client running on a standalone EC2 instance.

# Server setup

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


# Running the test script

Copy the test script into the home directory of the ubuntu user as e.g. 'hildebrand_cad.rb'

Run the test script in tmux so it persists when the SSH session is finished:

    tmux
    ruby hildebrand_cad.rb


# Retrieving the collected data


Retrieve the data files from the server with SCP, e.g.:

    scp -i ~/.ssh/EnergySparksTestEC2.pem ubuntu@<IP address>:cad_device_data.csv .





# Test script


For reference, here's a version of the test script that we've been using:


```ruby
ubuntu@ip-172-31-18-29:~$ cat hildebrand_cad.rb
require 'mqtt'
require 'json'
require 'date'
require 'csv'

def decode(message)
  dt = DateTime.now.strftime('%Y-%m-%d %H:%M:%S')

  return { dt: dt, w: 0.0, kwh: 0.0, status: 'nil message' } if message.nil?

  status = message['pan']['status']

  return { dt: dt, w: 0.0, kwh: 0.0, status: status } if status == 'rejoin_failed'

  begin
    w = message['elecMtr']['0702']['04']['00'].to_i(16).to_f
    w = w - 0xFFFFFFFF - 1 if w > 0x80000000 # exporting electricity

    kwh = message['elecMtr']['0702']['04']['01'].to_i(16).to_f
    m = message['elecMtr']['0702']['03']['01'].to_i(16).to_f
    d = message['elecMtr']['0702']['03']['02'].to_i(16).to_f
    kwh *= m /d

    {
      dt:     dt,
      w:      w,
      kwh:    kwh,
      status: status
    }
  rescue => e
    { dt: dt, w: 0.0, kwh: 0.0, status: e.message }
  end
end

def save_to_csv(data)
  CSV.open('./cad_device_data.csv', 'a') do |csv|
    csv << data.values
  end
end

loop do
  begin
    MQTT::Client.connect(
      :host => 'glowmqtt.energyhive.com',
      :username => ENV['GLO_LOGIN'],
      :password => ENV['GLO_PASSWORD']
    ) do |client|
      client.subscribe('SMART/HILD/' + ENV['GLO_DEVICE_MAC_ADDRESS'])
      client.get do |_topic, message|
        data = decode(JSON.parse(message))
        save_to_csv(data)
        puts data
      end
    end
  rescue => e
    dt = DateTime.now.strftime('%Y-%m-%d %H:%M:%S')
    puts e.message
    save_to_csv({ dt: dt, w: 0.0, kwh: 0.0, status: e.message })
  end
end
```
