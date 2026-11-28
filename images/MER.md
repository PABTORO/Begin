merDiagram
    PRODUCTOR ||--o{ RECEPCION : "entrega leche en"
    CENTRO_ACOPIO ||--o{ RECEPCION : "recibe en"
    RECEPCION ||--|| LOTE_PRODUCCION : "genera"
    LOTE_PRODUCCION ||--o{ RESULTADO_LABORATORIO : "se evalua en"
    LOTE_PRODUCCION ||--o{ PRODUCTO_TERMINADO : "procesa"
    CLIENTE ||--o{ PEDIDO : "realiza"
    PEDIDO ||--|{ DETALLE_PEDIDO : "contiene"
    PRODUCTO_TERMINADO ||--o{ DETALLE_PEDIDO : "se incluye en"

    PRODUCTOR {
        int id_productor PK
        string nombre_finca
        string municipio
        decimal produccion_diaria
    }

    CENTRO_ACOPIO {
        int id_centro_acopio PK
        string nombre_centro
        string municipio
    }

    RECEPCION {
        int id_recepcion PK
        int id_productor FK
        int id_centro_acopio FK
        datetime fecha_recepcion
        decimal cantidad_litros
        decimal temperatura_recepcion
    }

    LOTE_PRODUCCION {
        int id_lote PK
        int id_recepcion FK
        string codigo_tanque
        datetime fecha_procesamiento
        decimal rendimiento
    }

    RESULTADO_LABORATORIO {
        int id_analisis PK
        int id_lote FK
        datetime fecha_analisis
        decimal prueba_grasa
        decimal prueba_acidez
        string concepto_aprobacion
    }

    PRODUCTO_TERMINADO {
        int id_producto PK
        int id_lote FK
        string nombre_producto
        date fecha_vencimiento
        int stock_disponible
    }

    CLIENTE {
        int id_cliente PK
        string nombre_razon_social
        string nit_cedula
        string ciudad
        string email
    }

    PEDIDO {
        int id_pedido PK
        int id_cliente FK
        datetime fecha_pedido
        decimal total_facturado
        string estado_entrega
    }

    DETALLE_PEDIDO {
        int id_pedido PK, FK
        int id_producto PK, FK
        int cantidad
        decimal precio_unitario
    }
