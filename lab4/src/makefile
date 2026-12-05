CC=gcc
CFLAGS=-I.
LIBFLAGS= -c -fPIC
LDFLAGS = -pthread

all: parallel_min_max zombie_example process_memory 

parallel_min_max : utils.o find_min_max.o utils.h find_min_max.h
	$(CC) -o parallel_min_max utils.o find_min_max.o parallel_min_max.c $(CFLAGS)

zombie_example : 
	$(CC) -o zombie_example zombie_example.c $(CFLAGS)

process_memory : 
	$(CC) -o process_memory process_memory.c $(CFLAGS)

utils.o : utils.h
	$(CC) -o utils.o -c utils.c $(CFLAGS)

find_min_max.o : utils.h find_min_max.h
	$(CC) -o find_min_max.o -c find_min_max.c $(CFLAGS)

	parallel_sum: parallel_sum.o utils.o dynamic_sum.so
	$(CC) parallel_sum.o utils.o dynamic_sum.so -o parallel_sum $(CFLAGS)

parallel_sum.o: parallel_sum.c
	$(CC) -c parallel_sum.c -o parallel_sum.o $(CFLAGS)

dynamic_sum.so: dynamic_sum.o
	$(CC) -shared dynamic_sum.o -o dynamic_sum.so $(CFLAGS)

dynamic_sum.o: dynamic_sum.c
	$(CC) $(LIBFLAGS) dynamic_sum.c -o dynamic_sum.o $(CFLAGS)

