## Определение
Пространство имён: [KuzCode.NaurokApiClient](https://github.com/IhorKuzmichov/KuzCode.NaurokApiClient/tree/master/KuzCode.NaurokApiClient)

Инициализация нового экземпляра класса [NaurokUser](../NaurokUser).

## Перезагрузки
| Конструктор| Описание |
| --- | --- |
| [NaurokUser()](#naurokuser) | Конструктор по умолчанию. |
| [NaurokUser(HttpClientHandler)](#naurokuserhttpclienthandler) | Конструктор со специальным обработчиком. |

## NaurokUser()
Конструктор по умолчанию.
```csharp
public NaurokUser();
```
### Замечания
Использование этого конструктора эквивалентно вызову конструктора [NaurokUser(new HttpClientHandler()](#naurokuserhttpclienthandler).

## NaurokUser(HttpClientHandler)
Конструктор со специальным обработчиком.
```csharp
public NaurokUser(System.Net.Http.HttpMessageHandler handler);
```
### Параметры
* **handler** [HttpMessageHandler](https://docs.microsoft.com/en-us/dotnet/api/system.net.http.httpmessagehandler?view=net-5.0)  
Специальный обработчик
