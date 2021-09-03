Пространство имён: [KuzCode.NaurokApiClient](https://github.com/IhorKuzmichov/KuzCode.NaurokApiClient/tree/master/KuzCode.NaurokApiClient)

## GetSessionAsync(long)
Получить сессию выполнения теста.
``` csharp
public System.Threading.Tasks.Task<KuzCode.NaurokApiClient.TestPassingSession?> GetSessionAsync(long sessionId)
```
### Параметры
* **sessionId** [long](https://docs.microsoft.com/en-us/dotnet/api/system.int64?view=net-5.0)  
Идентификатор сессии.
### Возврат
[Task](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1?view=net-5.0)<[TestPassingSession](#)?>  
Сессия выполнения теста или `null`, если сессии не существует.
### Исключения
* [ArgumentOutOfRangeException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentoutofrangeexception?view=net-5.0)
* [HttpRequestException](https://docs.microsoft.com/en-us/dotnet/api/system.net.http.httprequestexception?view=net-5.0)