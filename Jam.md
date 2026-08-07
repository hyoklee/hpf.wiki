# CMake 3.18

CMake version on Jam is 3.18. HDF5 minimum is 3.26.

CMake 3.25 introduced `block()`. 
`tools/test/h5dump/CMakeTests.cmake` will break:

```
block (SCOPE_FOR POLICIES)
  if (POLICY CMP0219)
    cmake_policy (SET CMP0219 NEW)
    set (_H5DUMP_ATTR1_PATH /\\/attr1)
  else ()
    set (_H5DUMP_ATTR1_PATH /\\\\/attr1)
  endif ()
  ADD_H5_TEST (tattr-2 RESULT_CODE 0 --enable-error-stack -a ${_H5DUMP_ATTR1_PATH} --attribute /attr4 --attribute=/attr5 TARGET_FILE tattr.h5)
  ADD_H5_TEST (tattr-2-N RESULT_CODE 0 --enable-error-stack  TARGET_FILE tattr.h5 ANY_PATHS ${_H5DUMP_ATTR1_PATH} /attr4 /attr5)
endblock ()
```

# H5 New Version

Update cron job when a new version is released.

# HPF Location
`/mnt/hdf/hyoklee/hpf` has 1.0.0 clone.

