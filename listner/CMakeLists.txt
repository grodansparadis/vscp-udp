project(listner)

# Create the executable
add_executable(${PROJECT_NAME} listner.c
                      ../third-party/vscp-firmware/common/vscp-firmware-helper.c
                      ../third-party/vscp-firmware/common/vscp-aes.c
                      ../third-party/vscp-firmware/common/crc.c
)

include_directories(
  .
  ..
  ../third-party/vscp-firmware/common/
)

target_link_libraries(${PROJECT_NAME}
    m
)
