## Определение
Пространство имён: [KuzCode.NaurokApiClient](https://github.com/IhorKuzmichov/KuzCode.NaurokApiClient/tree/master/KuzCode.NaurokApiClient)  
Наследование: [object](https://docs.microsoft.com/en-us/dotnet/api/system.object?view=net-5.0) → NaurokUser

Класс для взаимодействия с API сайта "На Урок", доступным любому пользователю, включая неавторизованных.
```csharp
public class NaurokUser
```
## Конструкторы
| Конструктор| Описание |
| --- | --- |
| [NaurokUser()](NaurokUser-Конструкторы#naurokuser) | Конструктор по умолчанию. |
| [NaurokUser(HttpClientHandler)](NaurokUser-Конструкторы#naurokuserhttpclienthandler) | Конструктор со специальным обработчиком. |

## Методы
| Метод| Описание |
| --- | --- |
| [EndSessionAsync(long)](NaurokUser-Методы#getsessionasynclong) | Завершить сессию выполнения теста. |
| [Equals(object)](https://docs.microsoft.com/en-us/dotnet/api/system.object.equals?view=net-5.0#System_Object_Equals_System_Object_)| Определяет, равен ли указанный объект текущему объекту. (Унаследован от [object](https://docs.microsoft.com/en-us/dotnet/api/system.object?view=net-5.0)) |
| [GetFlashCardsAsync(long, string)](#) | Получить флеш-карты. |
| [GetHashCode()](https://docs.microsoft.com/en-us/dotnet/api/system.object.gethashcode?view=net-5.0#System_Object_GetHashCode) | Служит хеш-функцией по умолчанию. (Унаследован от [object](https://docs.microsoft.com/en-us/dotnet/api/system.object?view=net-5.0)) |
| [GetMatchGameCardsAndBestAsync(long, string)](#) | Получить карточки игры на сопостовление вопросов с ответами и лучшую (наименьшую) длительность игры. |
| [GetMatchGameCardsAsync(long, string)](#) | Получить карточки игры на сопостовление вопросов с ответами. |
| [GetSessionAsync(long)](#) | Получить сессию выполнения теста. |
| [GetType()](https://docs.microsoft.com/en-us/dotnet/api/system.object.gettype?view=net-5.0#System_Object_GetType) | Получает [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type?view=net-5.0) текущего экземпляра. (Унаследован от [object](https://docs.microsoft.com/en-us/dotnet/api/system.object?view=net-5.0)) |
| [MemberwiseClone()](https://docs.microsoft.com/en-us/dotnet/api/system.object.memberwiseclone?view=net-5.0#System_Object_MemberwiseClone) | Создает неглубокую копию текущего объекта. (Унаследован от [object](https://docs.microsoft.com/en-us/dotnet/api/system.object?view=net-5.0)) |
| [SaveAnswerAsync(TestPassingSession, long, long[], string?)](#) | Сохранить ответ на вопрос. |
| [SaveAnswerAsync(long, QuestionInfo, long[], bool, string?)](#) | Сохранить ответ на вопрос. |
| [SaveAnswerAsync(long, long, QuestionType, int, long[], bool, string?)](#) | Сохранить ответ на вопрос. |
| [SaveMatchGameResultAsync(long, TimeSpan, string)](#) | Сохранить результат прохождения игры на сопоставления вопросов с ответами. |
| [ToString()](https://docs.microsoft.com/en-us/dotnet/api/system.object.tostring?view=net-5.0#System_Object_ToString) | Возвращает строку, представляющую текущий объект. (Унаследован от [object](https://docs.microsoft.com/en-us/dotnet/api/system.object?view=net-5.0)) |