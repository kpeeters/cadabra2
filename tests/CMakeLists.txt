cmake_minimum_required(VERSION ${CADABRA_CMAKE_VERSION})
project(Cadabra)


#---------------------------------------------------------------------------
# Preamble.
#---------------------------------------------------------------------------

print_header("Configuring tests")

add_custom_target(check COMMAND ${CMAKE_CTEST_COMMAND} --output-on-failure)

# The tests run cadabra2-cli, which embeds Python; when the interpreter
# was found inside a virtual environment, the embedded interpreter does
# not see that venv's site-packages (e.g. sympy). So add the site
# directories of the interpreter we configured against explicitly. They
# go last so that the cadabra2 module from the build tree takes precedence.
if(WIN32)
  set(PYTHON_TEST_SITE "\\;${Python_SITEARCH}")
  if(NOT "${Python_SITELIB}" STREQUAL "${Python_SITEARCH}")
    set(PYTHON_TEST_SITE "${PYTHON_TEST_SITE}\\;${Python_SITELIB}")
  endif()
  set(PYTHONPATH "$ENV{PYTHONPATH}\\;${CMAKE_SOURCE_DIR}/libs/appdirs\\;${CMAKE_SOURCE_DIR}/core/packages\\;${CMAKE_SOURCE_DIR}/core\\;${CMAKE_BINARY_DIR}/core/packages\\;${CMAKE_BINARY_DIR}/core\\;${CMAKE_BINARY_DIR}/core/${CADABRA_BUILD_TYPE}\\;${CMAKE_SOURCE_DIR}/tests${PYTHON_TEST_SITE}")
else()
  set(PYTHON_TEST_SITE ":${Python_SITEARCH}")
  if(NOT "${Python_SITELIB}" STREQUAL "${Python_SITEARCH}")
    set(PYTHON_TEST_SITE "${PYTHON_TEST_SITE}:${Python_SITELIB}")
  endif()
  set(PYTHONPATH "$ENV{PYTHONPATH}:${CMAKE_SOURCE_DIR}/libs/appdirs:${CMAKE_BINARY_DIR}/core/packages:${CMAKE_SOURCE_DIR}/core/packages:${CMAKE_SOURCE_DIR}/core:${CMAKE_BINARY_DIR}/core/${CADABRA_BUILD_TYPE}:${CMAKE_BINARY_DIR}/core/:${CMAKE_SOURCE_DIR}/tests${PYTHON_TEST_SITE}")
endif()
message("-- Set PYTHONPATH for testing to ${PYTHONPATH}")

if (!WIN32)
  add_test(comparison     test_comparison)
endif()

# Notebooks with built-in tests.
#
set(CNBIN   ${CMAKE_SOURCE_DIR}/examples)
set(CDBOUT  ${CMAKE_BINARY_DIR}/tests)
set(DC      ${CMAKE_SOURCE_DIR}/client_server/cadabra2html.cc ${CMAKE_SOURCE_DIR}/core/DataCell.hh ${CMAKE_SOURCE_DIR}/core/DataCell.cc)
set(NBTESTS
  tut_quickstart
  tut_beginners
  tut_tensor_monomials
#  tut_for_previous_users
  tut_converge
  tut_fierz
  tut_gamma_matrix_algebra
  tut_poincare_algebra
  tut_string_states
  tut_bianchi_identities
  tut_schwarzschild
  tut_kaluza_klein
  tut_scalar_manipulations
  )
foreach(NBTEST ${NBTESTS})
  add_custom_command(OUTPUT  ${CDBOUT}/${NBTEST}.cdb
	 DEPENDS ${CNBIN}/${NBTEST}.cnb ${DC}
	 COMMAND cadabra2cadabra
	 ARGS    ${CNBIN}/${NBTEST}.cnb ${CDBOUT}/${NBTEST}.cdb
	 COMMENT "Creating ${NBTEST} notebook...")
  add_custom_target("${NBTEST}_test" ALL DEPENDS ${CDBOUT}/${NBTEST}.cdb)
  add_test(${NBTEST} ${CMAKE_BINARY_DIR}/core/cadabra2-cli ${CDBOUT}/${NBTEST}.cdb)
  set_tests_properties(${NBTEST} PROPERTIES
    ENVIRONMENT "PYTHONPATH=${PYTHONPATH};LANG=en_US.UTF-8;LC_ALL=en_US.UTF-8;PYTHONIOENCODING=utf-8"
    TIMEOUT     30
    )
endforeach()

# The main test suite.
#
set(RTESTS
  trigrat
  nevaluate
  index_positions
  forms
  packages
  manip
  modules
  integrals
  display
  dummies
  explicit_implicit
  trigonometric
  noncovariant
  algebra
  components
  factor
  field_theory
  gamma_paper
  implicit
  fierz
  selecting
  kaluza_klein
  paper
  programming
  basic
  meld
  numerical
  output
  substitute
  canonicalise
  derivative
  properties
  relativity
  spinors
  sympy_cdb
  symmetry
  vary
  young
  serialize
#  youngreduce
#  yrtrace
  )
if(MATHEMATICA_FOUND)
  set(RTESTS ${RTESTS} mma)
endif()
foreach(RTEST ${RTESTS})
  add_test(${RTEST} ${CMAKE_BINARY_DIR}/core/cadabra2-cli ${CMAKE_SOURCE_DIR}/tests/${RTEST}.cdb)
  # We need to set the Python path so that we pick up the correct cadabra2.so Python module
  # even if we did not do 'make install' yet.
  set_tests_properties(${RTEST} PROPERTIES
    ENVIRONMENT "PYTHONPATH=${PYTHONPATH};LANG=en_US.UTF-8;LC_ALL=en_US.UTF-8;PYTHONIOENCODING=utf-8"
    TIMEOUT 30
  )    
endforeach()

# This does not work properly, and on OSX it fails because we do not
# use any other include settings, unless we hard-code the path to
# where we expect gmpxx to be if Homebrew installed it.
if(APPLE)
   add_definitions("-I/usr/local/include")
endif()

if (!WIN32)
   find_library(GMP_LIB gmp REQUIRED)
   find_library(GMPXX_LIB gmpxx REQUIRED)
   include_directories(${CMAKE_SOURCE_DIR}/core ${GMPXX_LIB_INCLUDE_DIRS})
  add_executable(test_comparison test_comparison.cc)
  target_link_libraries(test_comparison cadabra2)
endif()
