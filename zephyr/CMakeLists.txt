if(CONFIG_JTAG_ASD)
    zephyr_library_named(zephyr-jtagasd)

    zephyr_library_sources(
        ${ZEPHYR_CURRENT_MODULE_DIR}/src/logging.c
        ${ZEPHYR_CURRENT_MODULE_DIR}/src/jtag_handler.c
    )

    add_compile_definitions(_GNU_SOURCE)

    zephyr_library_include_directories(${ZEPHYR_CURRENT_MODULE_DIR}/)
    target_include_directories(zephyr_interface INTERFACE ${ZEPHYR_CURRENT_MODULE_DIR}/inc)

endif()
