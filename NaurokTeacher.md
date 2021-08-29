## Определение
Пространство имён: [KuzCode.NaurokApiClient](https://github.com/IhorKuzmichov/KuzCode.NaurokApiClient/tree/master/KuzCode.NaurokApiClient)  
Наследование: [object](https://docs.microsoft.com/en-us/dotnet/api/system.object?view=net-5.0) → [NaurokUser](https://github.com/IhorKuzmichov/KuzCode.NaurokApiClient/wiki/NaurokUser) → NaurokTeacher

Класс для взаимодействия с API сайта "На Урок", доступным пользователям с правами учителя
```csharp
public class NaurokTeacher : NaurokUser
```
## Конструкторы
| Конструктор| Описание |
| --- | --- |
| [NaurokTeacher(string)](#) | Конструктор авторизации |
| [NaurokTeacher(string, HttpClientHandler)](#) | Конструктор авторизации со специальным обработчиком |

## Методы
| Метод| Описание |
| --- | --- |
| [EndSessionAsync(long)](#) | Завершить сессию выполнения теста. (Унаследованно от [NaurokUser](https://github.com/IhorKuzmichov/KuzCode.NaurokApiClient/wiki/NaurokUser)) |
| [Equals(object)](https://docs.microsoft.com/en-us/dotnet/api/system.object.equals?view=net-5.0#System_Object_Equals_System_Object_)| Определяет, равен ли указанный объект текущему объекту. (Унаследован от [object](https://docs.microsoft.com/en-us/dotnet/api/system.object?view=net-5.0)) |
| [FindTestDocumentsByQuestionAsync(long, bool)](#) | Найти документы с похожими вопросами. |
| [GetFlashCardsAsync(long)](#) | Получить флеш-карты. |
| [GetFlashCardsAsync(long, string)](#) | Получить флеш-карты. (Унаследованно от [NaurokUser](https://github.com/IhorKuzmichov/KuzCode.NaurokApiClient/wiki/NaurokUser)) |
| [GetHashCode()](https://docs.microsoft.com/en-us/dotnet/api/system.object.gethashcode?view=net-5.0#System_Object_GetHashCode) | Служит хеш-функцией по умолчанию. (Унаследован от [object](https://docs.microsoft.com/en-us/dotnet/api/system.object?view=net-5.0)) |
| [GetHomeworkDetailedReportAsync(long)](#) | Получить подробный отчёт о выполнении домашнего задания. |
| [GetHomeworkReportAsync(long)](#) | Получить общий отчёт о выполнении домашнего задания. |
| [GetMatchGameCardsAndBestAsync(long)](#) | Получить карточки игры на сопостовление вопросов с ответами и лучшую (наименьшую) длительность игры. |
| [GetMatchGameCardsAndBestAsync(long, string)](#) | Получить карточки игры на сопостовление вопросов с ответами и лучшую (наименьшую) длительность игры.  (Унаследованно от [NaurokUser](https://github.com/IhorKuzmichov/KuzCode.NaurokApiClient/wiki/NaurokUser)) |
| [GetMatchGameCardsAsync(long, string)](#) | Получить карточки игры на сопостовление вопросов с ответами. (Унаследованно от [NaurokUser](https://github.com/IhorKuzmichov/KuzCode.NaurokApiClient/wiki/NaurokUser)) |
| [GetQuestionInfoAsync(long)](#) | Получить информацию о вопросе. |
| [GetSessionAsync(long)](#) | Получить сессию выполнения теста. (Унаследованно от [NaurokUser](https://github.com/IhorKuzmichov/KuzCode.NaurokApiClient/wiki/NaurokUser)) |
| [GetTestDocumentAsync(long)](#) | Получить документ теста. |
| [GetType()](https://docs.microsoft.com/en-us/dotnet/api/system.object.gettype?view=net-5.0#System_Object_GetType) | Получает [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type?view=net-5.0) текущего экземпляра. (Унаследован от [object](https://docs.microsoft.com/en-us/dotnet/api/system.object?view=net-5.0)) |
| [MemberwiseClone()](https://docs.microsoft.com/en-us/dotnet/api/system.object.memberwiseclone?view=net-5.0#System_Object_MemberwiseClone) | Создает неглубокую копию текущего объекта. (Унаследован от [object](https://docs.microsoft.com/en-us/dotnet/api/system.object?view=net-5.0)) |
| [SaveAnswerAsync(TestPassingSession, long, long[], string?)](#) | Сохранить ответ на вопрос. (Унаследованно от [NaurokUser](https://github.com/IhorKuzmichov/KuzCode.NaurokApiClient/wiki/NaurokUser)) |
| [SaveAnswerAsync(long, QuestionInfo, long[], bool, string?)](#) | Сохранить ответ на вопрос. (Унаследованно от [NaurokUser](https://github.com/IhorKuzmichov/KuzCode.NaurokApiClient/wiki/NaurokUser)) |
| [SaveAnswerAsync(long, long, QuestionType, int, long[], bool, string?)](#) | Сохранить ответ на вопрос. (Унаследованно от [NaurokUser](https://github.com/IhorKuzmichov/KuzCode.NaurokApiClient/wiki/NaurokUser)) |
| [SaveMatchGameResultAsync(long, TimeSpan)](#) | Сохранить результат прохождения игры на сопоставления вопросов с ответами. |
| [SaveMatchGameResultAsync(long, TimeSpan, string)](#) | Сохранить результат прохождения игры на сопоставления вопросов с ответами. (Унаследованно от [NaurokUser](https://github.com/IhorKuzmichov/KuzCode.NaurokApiClient/wiki/NaurokUser)) |
| [ToString()](https://docs.microsoft.com/en-us/dotnet/api/system.object.tostring?view=net-5.0#System_Object_ToString) | Возвращает строку, представляющую текущий объект. (Унаследован от [object](https://docs.microsoft.com/en-us/dotnet/api/system.object?view=net-5.0)) |