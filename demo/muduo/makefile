CFLAG= -std=c++11 -I ../../build/muduo-new/include/
LFLAG= -L../../build/muduo-new/lib -lmuduo_net -lmuduo_base -pthread -Wl,--disable-new-dtags,-rpath,'$$ORIGIN/../../build/muduo-new/lib'
all: server client
server: server.cpp
	g++  $(CFLAG) $^ -o $@ $(LFLAG)
client: client.cpp
	g++  $(CFLAG) $^ -o $@ $(LFLAG)
