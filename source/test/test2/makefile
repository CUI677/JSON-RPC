CFLAG= -std=c++11 -I ../../../build/muduo-new/include/
LFLAG= -L../../../build/muduo-new/lib -ljsoncpp -lmuduo_net -lmuduo_base -pthread -Wl,--disable-new-dtags,-rpath,'$$ORIGIN/../../../build/muduo-new/lib'
all : reg_server rpc_server rpc_client
reg_server : registry_server.cpp
	g++  -g $(CFLAG) $^ -o $@ $(LFLAG)
rpc_server : rpc_server.cpp
	g++  -g $(CFLAG) $^ -o $@ $(LFLAG)
rpc_client : rpc_client.cpp
	g++  -g $(CFLAG) $^ -o $@ $(LFLAG)
