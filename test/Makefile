# avpack test makefile

ROOT := ../..
AVPACK := $(ROOT)/avpack
FFBASE := $(ROOT)/ffbase

include $(FFBASE)/conf.mk

EXE := avpack-test$(DOTEXE)

OBJ := main.o \
	\
	bmp.o \
	jpg.o \
	png.o \
	\
	m3u.o \
	pls.o \
	cue.o \
	\
	apetag.o \
	vorbistag.o \
	\
	icy.o \
	compat.o \
	reader.o \
	writer.o

default: $(EXE)

clean:
	$(RM) $(EXE) $(OBJ)

CFLAGS += -MMD -MP -I$(AVPACK) -I$(FFBASE) \
	-Wall \
	-fvisibility=hidden -fno-strict-aliasing
CFLAGS += -DFF_DEBUG -O0 -g
CXXFLAGS += $(CFLAGS)
CFLAGS += -std=gnu99
# CFLAGS += -fsanitize=address
# LINKFLAGS += -fsanitize=address

-include $(wildcard *.d)

%.o: $(AVPACK)/test/%.c
	$(C) $(CFLAGS) $< -o $@

%.o: $(AVPACK)/test/%.cpp
	$(CXX) $(CXXFLAGS) $< -o $@

$(EXE): $(OBJ)
	$(LINK) $+ $(LINKFLAGS) -o $@
