test

[[doxygen:overloaded function]]

[[doxygen:dox]]


## config

doxygen -G Doxygen # initialize a config file 

```

INPUT                  = .

FILE_PATTERNS          = *.c \
                         *.cc \
                         *.cxx \
                         *.cpp \
                         *.c++ \
                         *.dox


EXCLUDE                =

GENERATE_XML           = NO

CALL_GRAPH             = NO

```

## web server

python3 -m http.server 8000 
