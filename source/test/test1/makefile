CFLAG= -std=c++11 -I ../../../build/muduo-new/include/
LFLAG= -L../../../build/muduo-new/lib -lmuduo_net -lmuduo_base -ljsoncpp -pthread -Wl,--disable-new-dtags,-rpath,'$$ORIGIN/../../../build/muduo-new/lib'
all : client server
server : test_server.cpp
	g++  -g $(CFLAG) $^ -o $@ $(LFLAG)
client : test_client.cpp
	g++  -g $(CFLAG) $^ -o $@ $(LFLAG)
