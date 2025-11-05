idf_component_register(SRCS "oled_esp32.c"
                       INCLUDE_DIRS "."
                       REQUIRES esp_driver_spi u8g2 u8g2-hal-esp-idf )
