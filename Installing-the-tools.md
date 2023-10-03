# Installing STAR

1. Download STAR

```
wget https://github.com/alexdobin/STAR/archive/2.7.11a.tar.gz
tar -xzf 2.7.11a.tar.gz
cd STAR-2.7.11a
--2023-10-01 16:28:18--  https://github.com/alexdobin/STAR/archive/2.7.11a.tar.gz
```

2. Brew gcc
```
brew install gcc
```

3. Make STAR.
```
source % make STARforMacStatic CXX=/opt/homebrew/Cellar/gcc/13.2.0/bin/g++-13 CXXFLAGS_SIMD=-std=c++11
```
_Note, an error may arise from the STAR compilation, especially if using a different C++. Run source % make clean before trying anything else if this occurs._
# Installing Python packages (HTSeq, Biomart, Conorm, DESeq2)

1. Open Python environment
2. Install packages
```
pip3 install HTSeq;
pip3 install biomart;
pip3 install conorm;
pip3 install pydeseq2;
```


