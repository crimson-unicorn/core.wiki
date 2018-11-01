## All the Right Code in All the Right Places
### Clone Unicorn codebase or just a part of its analytic pipeline. Be aware of scary dependencies, as always.

We recommend Linux `Ubuntu` environment with the following dependencies installed. We make things easy for you. Just copy and paste the lines below on your Terminal. Make sure you have the right privileges to do so.
```
apt-get install -y sudo python g++-4.9 libz-dev python-pip python-dev build-essential 
pip install numpy scipy scikit-learn
```

Now, you can:
- Download the parser code: ```make prepare_parsers```
- Download the graph analysis code: `make prepare_graphchi`
- Download the modeling code: `make prepare_modeling`
- Download `libPVM` code (to parse `Cadets` dataset): `make prepare_libpvm`
- Download them **all** at once: `make prepare`

Now you can proceed to download [datasets](Datasets), or if you have already done so, [run the experiments](Experiments).