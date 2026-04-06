CFLAG= -std=c++11 -I ../../../build/muduo-new/include/
LFLAG= -L../../../build/muduo-new/lib -ljsoncpp -lmuduo_net -lmuduo_base -pthread -Wl,--disable-new-dtags,-rpath,'$$ORIGIN/../../../build/muduo-new/lib'
all : server publish_client subscribe_client
server : server.cpp
	g++  -g $(CFLAG) $^ -o $@ $(LFLAG)
publish_client : publish_client.cpp
	g++  -g $(CFLAG) $^ -o $@ $(LFLAG)
subscribe_client : subscribe_client.cpp
	g++  -g $(CFLAG) $^ -o $@ $(LFLAG)
