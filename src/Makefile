# ---------------------
# ALBM v2.0 Makefile (GNU + Intel)
# ---------------------

# Defining variables
sources = $(wildcard *.f90)
objects = $(sources:%.f90=%.o)
modules = $(wildcard *.mod)

FC ?= mpif90
FC_SHOW := $(shell mpif90 -show 2>/dev/null)

# Default prefix on Ubuntu/Mint
NETCDF_HOME ?= /usr

# Try to locate PnetCDF Fortran module directory on Debian/Ubuntu layouts
# Example: /usr/lib/x86_64-linux-gnu/fortran/gfortran-mod-15/pnetcdf.mod
PNETCDF_MODDIR := $(dir $(firstword $(wildcard /usr/lib/*/fortran/gfortran-mod-*/pnetcdf.mod)))

# Common include flags
INCFLAGS = -I$(NETCDF_HOME)/include -I/usr/include
ifeq ($(PNETCDF_MODDIR),)
  # If not found, user can set PNETCDF_MODDIR manually:
  # make PNETCDF_MODDIR=/path/to/dir/containing/pnetcdf.mod
else
  INCFLAGS += -I$(PNETCDF_MODDIR)
endif

# Module output dir flags
ifeq ($(findstring gfortran,$(FC_SHOW)),gfortran)
  MODFLAGS = -J.
else
  MODFLAGS = -module .
endif

# Compiler flags
ifeq ($(findstring gfortran,$(FC_SHOW)),gfortran)
  # GNU Fortran
  ifeq ($(DEBUG), 1)
    FFLAGS = -O0 -g -cpp -fbacktrace -fcheck=all -ffpe-trap=invalid,zero,overflow -fallow-invalid-boz $(MODFLAGS)
  else
    FFLAGS = -O3 -cpp -fallow-invalid-boz $(MODFLAGS)
  endif
else
  # Intel Fortran (ifort/ifx)
  ifeq ($(DEBUG), 1)
    FFLAGS = -g -fpp -traceback -CB -fpe0 $(MODFLAGS)
  else
    FFLAGS = -O3 -fpp -traceback -fpe0 $(MODFLAGS)
  endif
endif

FFLAGS += $(INCFLAGS)

# Linker flags & libs
LDFLAGS =

# Library search paths
LIBDIRS = -L$(NETCDF_HOME)/lib -L/usr/lib64 -L/usr/lib/x86_64-linux-gnu

# Base library always needed
LIBS_BASE = -lpnetcdf

# Add pnetcdff (Fortran interface) only if available
HAVE_PNETCDFF := $(shell \
  test -f "$(NETCDF_HOME)/lib/libpnetcdff.so" -o -f "$(NETCDF_HOME)/lib/libpnetcdff.a" && echo 1 || \
  (ldconfig -p 2>/dev/null | grep -q "libpnetcdff" && echo 1 || echo 0) \
)
ifeq ($(HAVE_PNETCDFF),1)
  LIBS_EXTRA = -lpnetcdff
else
  LIBS_EXTRA =
endif

LIBS = $(LIBDIRS) $(LIBS_EXTRA) $(LIBS_BASE)

# Compile/link commands
f90comp = mpif90 $(FFLAGS) -c
f90link = mpif90 $(LDFLAGS) -o

# ---------------------
# Targets
# ---------------------

ALBM.exe : $(objects)
	$(f90link) ALBM.exe $(objects) $(LIBS)

bLake.o : bLake.f90 simulation_mod.o read_data_mod.o sensitivity_mod.o
	$(f90comp) bLake.f90

sensitivity_mod.o : sensitivity_mod.f90 sim_coupler_mod.o io_utilities_mod.o read_data_mod.o shr_ctrl_mod.o shr_typedef_mod.o shr_param_mod.o
	$(f90comp) sensitivity_mod.f90

simulation_mod.o : simulation_mod.f90 sim_coupler_mod.o shr_param_mod.o shr_typedef_mod.o read_data_mod.o
	$(f90comp) simulation_mod.f90

sim_coupler_mod.o : sim_coupler_mod.f90 thermal_mod.o soil_thermal_mod.o shr_ctrl_mod.o bubble_mod.o carbon_cycle_mod.o diagenesis_mod.o read_data_mod.o shr_kind_mod.o shr_typedef_mod.o boundary_mod.o math_utilities_mod.o
	$(f90comp) sim_coupler_mod.f90

diagenesis_mod.o : diagenesis_mod.f90 data_buffer_mod.o phy_utilities_mod.o bg_utilities_mod.o shr_ctrl_mod.o shr_param_mod.o
	$(f90comp) diagenesis_mod.f90

carbon_cycle_mod.o : carbon_cycle_mod.f90 phy_utilities_mod.o data_buffer_mod.o bg_utilities_mod.o shr_ctrl_mod.o shr_param_mod.o shr_typedef_mod.o
	$(f90comp) carbon_cycle_mod.f90

bubble_mod.o : bubble_mod.f90 data_buffer_mod.o phy_utilities_mod.o shr_ctrl_mod.o shr_kind_mod.o shr_typedef_mod.o
	$(f90comp) bubble_mod.f90

soil_thermal_mod.o : soil_thermal_mod.f90 phy_utilities_mod.o data_buffer_mod.o shr_kind_mod.o shr_ctrl_mod.o shr_param_mod.o
	$(f90comp) soil_thermal_mod.f90

thermal_mod.o : thermal_mod.f90 phy_utilities_mod.o data_buffer_mod.o shr_ctrl_mod.o shr_param_mod.o shr_typedef_mod.o
	$(f90comp) thermal_mod.f90

boundary_mod.o : boundary_mod.f90 data_buffer_mod.o bg_utilities_mod.o phy_utilities_mod.o radiation_mod.o
	$(f90comp) boundary_mod.f90

radiation_mod.o : radiation_mod.f90 shr_kind_mod.o phy_const_mod.o math_utilities_mod.o radiation_io_mod.o data_buffer_mod.o phy_utilities_mod.o
	$(f90comp) radiation_mod.f90

data_buffer_mod.o : data_buffer_mod.f90 shr_ctrl_mod.o shr_typedef_mod.o phy_utilities_mod.o read_data_mod.o
	$(f90comp) data_buffer_mod.f90

radiation_io_mod.o : radiation_io_mod.f90 shr_kind_mod.o shr_ctrl_mod.o io_utilities_mod.o math_utilities_mod.o
	$(f90comp) radiation_io_mod.f90

read_data_mod.o : read_data_mod.f90 shr_ctrl_mod.o shr_typedef_mod.o shr_param_mod.o io_utilities_mod.o phy_utilities_mod.o math_utilities_mod.o bg_const_mod.o
	$(f90comp) read_data_mod.f90

io_utilities_mod.o : io_utilities_mod.f90 shr_kind_mod.o shr_typedef_mod.o shr_ctrl_mod.o math_utilities_mod.o
	$(f90comp) io_utilities_mod.f90

bg_utilities_mod.o : bg_utilities_mod.f90 bg_const_mod.o phy_const_mod.o shr_param_mod.o shr_ctrl_mod.o math_utilities_mod.o
	$(f90comp) bg_utilities_mod.f90

phy_utilities_mod.o : phy_utilities_mod.f90 phy_const_mod.o shr_ctrl_mod.o shr_typedef_mod.o shr_kind_mod.o
	$(f90comp) phy_utilities_mod.f90

math_utilities_mod.o : math_utilities_mod.f90 shr_kind_mod.o shr_ctrl_mod.o
	$(f90comp) math_utilities_mod.f90

bg_const_mod.o : bg_const_mod.f90 shr_kind_mod.o shr_ctrl_mod.o
	$(f90comp) bg_const_mod.f90

phy_const_mod.o : phy_const_mod.f90 shr_kind_mod.o
	$(f90comp) phy_const_mod.f90

shr_param_mod.o : shr_param_mod.f90 shr_kind_mod.o
	$(f90comp) shr_param_mod.f90

shr_ctrl_mod.o : shr_ctrl_mod.f90 shr_kind_mod.o shr_typedef_mod.o
	$(f90comp) shr_ctrl_mod.f90

shr_typedef_mod.o : shr_typedef_mod.f90 shr_kind_mod.o
	$(f90comp) shr_typedef_mod.f90

shr_kind_mod.o : shr_kind_mod.f90
	$(f90comp) shr_kind_mod.f90

# ---------------------
# Cleaning everything
# ---------------------
.PHONY: clean
clean:
	-rm -f ALBM.exe $(objects) $(modules)