idf_component_register(SRCS take_picture.c
                        INCLUDE_DIRS .
                        REQUIRES nvs_flash esp_psram esp_netif esp_wifi esp_http_server esp_http_client) 
