CXX = g++
CXXFLAGS = -std=c++17
SFML = -lsfml-graphics -lsfml-window -lsfml-system

all: timber

timber: Timber.cpp
	$(CXX) Timber.cpp -o timber $(SFML)

run:
	./timber

clean:
	rm timber
