## Generating a new Tor Network

If you don't want to use the pre-generated examples in `shadow-plugin-tor/resource` or you want to customize the network, you can generate your own. **The following process assumes you have an Internet connection and that the Shadow base directory exists in your home directory at `~/`.**

### Prepare Alexa website data

The following produces `alexa-top-1000-ips.csv`: a csv list of the top 1000 servers.

```bash
wget http://s3.amazonaws.com/alexa-static/top-1m.csv.zip
unzip top-1m.csv.zip
python ~/shadow-plugin-tor/tools/parsealexa.py
```

### Prepare Tor metrics data

This process requires lots of data and metrics from Tor. Be prepared to wait for the following downloads to complete.

**NOTE**: you may want to modify the URLs below to grab more up-to-date metrics data.

```bash
wget https://collector.torproject.org/archive/relay-descriptors/server-descriptors/server-descriptors-2013-04.tar.xz
tar xaf server-descriptors-2013-04.tar.xz
wget https://collector.torproject.org/archive/relay-descriptors/extra-infos/extra-infos-2013-04.tar.xz
tar xaf extra-infos-2013-04.tar.xz
wget https://collector.torproject.org/archive/relay-descriptors/consensuses/consensuses-2013-04.tar.xz
tar xaf consensuses-2013-04.tar.xz
wget https://metrics.torproject.org/stats/clients.csv
```

### Start generating!

**NOTES**:
  + You'll need to use one of the consensus files from the consensuses-2013-04 directory in the following steps.
  + Make sure you have already build `shadow-plugin-tor` (using './setup build') because this process requires the `tor` and `tor-gencert` binaries to complete successfully.

```bash
export PATH=${PATH}:~/shadow-plugin-tor/build/tor/src/or:~/shadow-plugin-tor/build/tor/src/tools
mkdir mytor
cd mytor
python ~/shadow-plugin-tor/tools/generate.py --help
python ~/shadow-plugin-tor/tools/generate.py --nauths 1 --nrelays 20 --nclients 200 --nservers 20 --fweb 0.90 --fbulk 0.10 --nperf50k 10 --nperf1m 10 --nperf5m 10 ../alexa-top-1000-ips.csv ../2013-04-30-23-00-00-consensus ../server-descriptors-2013-04/ ../extra-infos-2013-04/ ../clients.csv
```

