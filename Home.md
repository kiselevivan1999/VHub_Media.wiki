graph TD;
    Client[Клиентское приложение] -->|HTTP запросы| API[API Gateway];
    API --> AuthService[Сервис аутентификации];
    API --> ProductService[Сервис продуктов];
    API --> OrderService[Сервис заказов];
    
    AuthService --> DatabaseAuth[(База данных аутентификации)];
    ProductService --> DatabaseProduct[(База данных продуктов)];
    OrderService --> DatabaseOrder[(База данных заказов)];
    
    OrderService --> PaymentService[Сервис оплаты];
    PaymentService --> PaymentGateway[Платежный шлюз];
