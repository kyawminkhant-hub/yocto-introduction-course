CROSS_COMPILE := aarch64-linux-
CC := $(CROSS_COMPILE)gcc

BUILD_DIR := build

CFLAGS := -fPIC
LDFLAGS := -L. -Wl,-rpath,'$$ORIGIN'

TARGET := hello
LIB := libmessage.so

.PHONY: all clean

all: $(TARGET) $(LIB)

$(BUILD_DIR):
	mkdir -p $(BUILD_DIR)

$(TARGET): $(BUILD_DIR)/main.o $(LIB)
	$(CC) $< $(LDFLAGS) -lmessage -o $@

$(LIB): $(BUILD_DIR)/message.o
	$(CC) -shared $< -o $@

$(BUILD_DIR)/main.o: main.c message.h | $(BUILD_DIR)
	$(CC) $(CFLAGS) -c $< -o $@

$(BUILD_DIR)/message.o: message.c message.h | $(BUILD_DIR)
	$(CC) $(CFLAGS) -c $< -o $@

clean:
	rm -rf $(TARGET) $(LIB) $(BUILD_DIR)
