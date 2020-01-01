1. Remove old driver
<pre>sudo modprobe -r mt76x0e</pre>

2. Install necessary packages to make compilation
<pre>sudo apt-get install git build-essential linux-headers-generic libelf-dev dkms</pre>

3. Download this new driver and install it
<pre>git clone https://github.com/neurobin/MT7630E.git
cd MT7630E

sudo ./install
sudo make dkms</pre>

After running these command, your Mediatek MT7630e card will be running properly.