## Checkout BellyDynamic
```
git clone https://github.com/scorelab/BellyDynamic.git

cd BellyDynamic-<version>
```

## Install Snap
```
wget https://snap.stanford.edu/snappy/release/snap-3.0.2-3.0-centos6.5-x64-py2.6.tar.gz

tar zxvf snap-3.0.2-3.0-centos6.5-x64-py2.6.tar.gz

cd snap-3.0.2-3.0-centos6.5-x64-py2.6

sudo python setup.py install & cd ..

cp snap-3.0.2-3.0-centos6.5-x64-py2.6/snap.py ./bellydynamic-adv/

cp snap-3.0.2-3.0-centos6.5-x64-py2.6/_snap.so ./bellydynamic-adv/

chmod +x ./bellydynamic-adv/snap.py

chmod +x ./bellydynamic-adv/_snap.so
```

## Load CollegeMsg dataset
```
python ./bellydynamic-adv/SchemaGraph.py
```

## Load Steam Sweden dataset
```
python ./bellydynamic-adv/SwedenGraph.py
```

