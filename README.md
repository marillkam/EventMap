1. Установите Visual Studio 2022 (Community) с компонентами:
   - ASP.NET and web development
   - .NET 8.0 SDK

2. Установите SQL Server (LocalDB входит в Visual Studio).

3. Откройте файл EventMapApp.sln в Visual Studio.

4. Восстановите пакеты NuGet (правой кнопкой на решении → Restore NuGet Packages).

5. В консоли диспетчера пакетов выполните: Update-Database

6. Запустите проект клавишей F5.

7. При первом запуске автоматически создаются:
   - база данных EventMapDb
   - роли Admin и User
   - учётная запись администратора:
     Email: admin@eventmap.ru
     Пароль: Admin123!
   - тестовые события

8. После запуска браузер откроется по адресу https://localhost:7065

Для входа в админ-панель используйте учётные данные администратора.
