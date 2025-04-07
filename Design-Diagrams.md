### Class Diagram
**Legend**
- **Presentation Layer:** all classes called ViewModel
- **Domain Layer:** entities/data classes (Mission, Streak, User, Reaction, Article, Source, NewsResponse, SourcesResponse, NewsBiasResponse, AllSidesData, Publication)
- **Model Layer:** all classes called ModelImpl
- **Service Layer:** all classes called RepositoryImpl

**Note:**
- Each ModelImpl is the implementation of its corresponding Model interface. Model interfaces are not shown in the diagram for readibility. ViewModels call on functions in the Model interface, which are implemented in ModelImpl, to communicate while providing a layer of abstraction.
- Each RepositoryImpl is the implementation of its corresponding Repository interface. Repository interfaces are not shown in the diagram for readability. ModelImpls call on functions in the Repository interface, which are implemented in RepositoryImpl, to communicate while providing a layer of abstraction.

```mermaid
classDiagram
%%========================
%%        DOMAIN
%%========================

%%========================
%%        Entities
%%========================

class Mission {
  +String id
  +String name
  +String description
  +Int targetCount
  +Int currentCount
  +Boolean isCompleted
  +String type
}

class Streak {
  +Int count
  +String lastReadDate
}

class User {
  +String email
  +String uid
  +String username
  +Boolean loggedIn
}

class Reaction {
  +String userID
  +Article article
  +String reaction
  +Long timestamp
}

class Article {
  +Source source
  +String author
  +String title
  +String description
  +String url
  +String urlToImage
  +String publishedAt
  +String content
}

class Source {
  +String id
  +String name
  +String description
  +String url
  +String category
  +String language
  +String country
}

class NewsResponse {
  +String status
  +Int totalResults
  +List<Article> articles
}

class SourcesResponse {
  +String status
  +List<Source> sources
}

class NewsBiasResponse {
  +List<AllSidesData> allsides_media_bias_ratings
}

class AllSidesData {
  +Publication publication
}

class Publication {
  +String allsides_url
  +String media_bias_rating
  +String source_name
  +String source_type
  +String source_url
}

%%========================
%%    Entity Relationships
%%========================

Reaction --> Article
NewsBiasResponse *-- AllSidesData
AllSidesData *-- Publication
NewsResponse *-- Article
SourcesResponse *-- Source
Article *-- Source

User --> Reaction
User --> Mission
User --> Streak


%%============================
%%      PRESENTATION
%%============================

%%============================
%%      Viewmodels
%%============================

class LoginViewModel {
  
  -validateLoginInputUseCase: ValidateLoginInputUseCase
  -loginModel: LoginModel
  -logger: Logger
  +loginState: LoginState
  +showErrorDialog: Boolean

  +onEmailInputChange(newValue)
  +onPasswordInputChange(newValue)
  +onToggleVisualTransformation()
  +onLoginClick()
  -checkInputValidation()
  -processInputValidationType(type)
}

class RegisterViewModel {
  
  -validateRegisterInputUseCase: ValidateRegisterInputUseCase
  -registerModel: RegisterModel
  -logger: Logger
  +registerState: RegisterState
  +showErrorDialog: Boolean
  -_isUsernameTaken: MutableState&lt;Boolean&gt;
  -_isEmailAlreadyUsed: MutableState&lt;Boolean&gt;
  -_isUserNameTakenErrorMessage: String
  -_isEmailAlreadyUsedErrorMessage: String
  -_defaultErrorMessage: String

  +onEmailInputChange(newValue)
  +onUsernameInputChange(newValue)
  +onPasswordInputChange(newValue)
  +onPasswordRepeatedInputChange(newValue)
  +onToggleVisualTransformationPassword()
  +onToggleVisualTransformationPasswordRepeated()
  +onRegisterClick()
  -checkInputValidation()
  -processInputValidationType(type)
}

class GoalsViewModel {

  -goalsModel: GoalsModel
  -userModel: UserModel
  -logger: Logger
  +streakCount: LiveData&lt;Int&gt;
  +hasLoggedToday: State&lt;Boolean&gt;
  +missions: LiveData&lt;List&lt;Mission&gt;&gt;

  -fetchStreak()
  -fetchMissions()
  +logArticleRead(article)
}

class CondensedNewsArticleViewModel {

  -condensedNewsArticleModel: CondensedNewsArticleModel
  -userModel: UserModel
  -logger: Logger
  +currentArticleUrl: StateFlow&lt;String?&gt;
  +articleText: StateFlow&lt;String&gt;
  +summarizedText: StateFlow&lt;String&gt;

  +fetchArticleText(url)
  +fetchSummarizedText(url, text)
  +clearCondensedArticleState()
  +clearSummarizedText()
  +clearArticleText()
}

class HomeViewModel {

  -userModel: UserModel
  -homeModel: HomeModel
  -logger: Logger
  +articleReactions: LiveData&lt;Map&lt;String, String?&gt;&gt;

  +fetchReaction(article, onResult)
  +updateReaction(article, reaction)
}


class NewsViewModel {
  -newsModel: NewsModel
  -logger: Logger
  -hasFetchedNews: Boolean
  -_isFiltering: MutableStateFlow<Boolean>

  +articles: LiveData&lt;List&lt;Article&gt;&gt;
  +isFiltering: StateFlow&lt;Boolean&gt;

  +fetchTopHeadlines(forceFetch)
  +fetchEverythingBySearch(searchQuery)
  +fetchTopHeadlinesByCategory(category)
  +fetchTopHeadlinesByCountry(country)
  +fetchEverythingByDateRange(dateRange)
  +fetchBiasForSource(sourceName, onResult)
}

class SavedArticlesViewModel {

  -userModel: UserModel
  -savedArticlesModel: SavedArticlesModel
  -logger: Logger
  +savedArticles: LiveData&lt;List&lt;Article&gt;&gt;

  +saveArticle(article)
  +deleteSavedArticle(article)
  +fetchSavedArticles()
}

class SettingsViewModel {
  -userModel: UserModel
  - settingsModel: SettingsModel
  -logger: Logger

  +username: StateFlow&lt;String?&gt;
  +email: StateFlow&lt;String?&gt;
  +numWordsToSummarize: StateFlow&lt;Int&gt;

  -_logoutState: MutableStateFlow&lt;Boolean?&gt;
  +logoutState: StateFlow&lt;Boolean?&gt;

  -_isDeletingAccount: MutableStateFlow&lt;Boolean&gt;
  +isDeletingAccount: StateFlow&lt;Boolean&gt;

  -_deleteAccountState: MutableStateFlow&lt;DeleteAccountResult?&gt;
  +deleteAccountState: StateFlow&lt;DeleteAccountResult?&gt;

  -_hasLoadedNumWordsToSummarize: MutableStateFlow&lt;Boolean&gt;
  +hasLoadedNumWordsToSummarize: StateFlow&lt;Boolean&gt;

  +fetchNumWordsToSummarize()
  +resetHasLoadedNumWordsToSummarize()
  +updateNumWordsToSummarize(newNumWords)
  +fetchUsername()
  +fetchEmail()
  +logout()
  +resetLogoutState()
  +deleteAccount(password)
  +resetDeleteAccountState()
}

class FriendsViewModel {
  -userModel: UserModel
  -friendsModel: FriendsModel
  -logger: Logger

  +friends: LiveData&lt;List&lt;String&gt;&gt;
  +searchQuery: StateFlow&lt;String&gt;
  +recentlyAddedFriend: StateFlow&lt;String?&gt;
  +showErrorDialog: Boolean
  +errorDialogMessage: String?

  -_selfAddAttemptErrorMessage: String
  -_alreadyAddedFriendErrorMessage: String
  -_userNotFoundErrorMessage: String
  -_defaultErrorMessage: String

  +updateSearchQuery(newQuery)
  +fetchFriends()
  +addFriend(friendUsername)
  +removeFriend(friendUsername)
}

class SocialViewModel {
  -userModel: UserModel
  -socialModel: SocialModel
  -logger: Logger

  -_isLoading: MutableStateFlow&lt;Boolean&gt;
  +isLoading: StateFlow&lt;Boolean&gt;

  -_errorMessage: MutableStateFlow&lt;String?&gt;
  +errorMessage: StateFlow&lt;String?&gt;

  +friendsMap: StateFlow&lt;Map&lt;String, String&gt;&gt;
  +reactions: StateFlow&lt;List&lt;Reaction&gt;&gt;
  +searchQuery: StateFlow&lt;String&gt;
  +filteredReactions: StateFlow&lt;List&lt;Reaction&gt;&gt;

  +updateSearchQuery(newQuery)
  +fetchFriends()
  +fetchFriendsReactions(friendIds)
}

%%============================
%%      Viewmodels to Model Relationships
%%============================

LoginViewModel --> LoginModelImpl
RegisterViewModel --> RegisterModelImpl
GoalsViewModel --> GoalsModelImpl
GoalsViewModel --> UserModelImpl
CondensedNewsArticleViewModel --> CondensedNewsArticleModelImpl
CondensedNewsArticleViewModel --> UserModelImpl
HomeViewModel --> HomeModelImpl
HomeViewModel --> UserModelImpl
NewsViewModel --> NewsModelImpl
SavedArticlesViewModel --> SavedArticlesModelImpl
SavedArticlesViewModel --> UserModelImpl
SettingsViewModel --> SettingsModelImpl
SettingsViewModel --> UserModelImpl
FriendsViewModel --> FriendsModelImpl
FriendsViewModel --> UserModelImpl
SocialViewModel --> SocialModelImpl
SocialViewModel --> UserModelImpl


%%============================
%%      MODEL
%%============================

%%============================
%%      Models
%%============================


class LoginModelImpl {
  -authRepository: AuthRepository

  +performLogin(email, password)
}

class RegisterModelImpl {
  -authRepository: AuthRepository

  +performRegistration(email, username, password, isUsernameTaken, isEmailAlreadyUsed)
}

class GoalsModelImpl {

  -goalsRepository: GoalsRepository
  -_streakCount: MutableLiveData&lt;Int&gt;
  +streakCount: LiveData&lt;Int&gt;
  -_lastReadDate: MutableLiveData&lt;String&gt;
  -_hasLoggedToday: MutableState&lt;Boolean&gt;
  +hasLoggedToday: State&lt;Boolean&gt;
  -_missions: MutableLiveData&lt;List&lt;Mission&gt;&gt;
  +missions: LiveData&lt;List&lt;Mission&gt;&gt;
  -coroutineScope: CoroutineScope

  +startStreakListener(userId)
  +startMissionsListener(userId)
  +logArticleRead(userId, article)
}

class CondensedNewsArticleModelImpl {

  -condensedNewsArticleRepository: CondensedNewsArticleRepository
  -settingsRepository: SettingsRepository
  -_currentArticleUrl: MutableStateFlow&lt;String?&gt;
  +currentArticleUrl: StateFlow&lt;String?&gt;
  -_articleText: MutableStateFlow&lt;String&gt;
  +articleText: StateFlow&lt;String&gt;
  -_summarizedText: MutableStateFlow&lt;String&gt;
  +summarizedText: StateFlow&lt;String&gt;

  +fetchArticleText(url)
  +fetchSummarizedText(url, text, userID)
  +clearCondensedArticleState()
  +clearSummarizedText()
  +clearArticleText()
}

class HomeModelImpl {

  -homeRepository: HomeRepository
  -goalsRepository: GoalsRepository
  -_articleReactions: MutableLiveData&lt;Map&lt;String, String?&gt;&gt;
  +articleReactions: LiveData&lt;Map&lt;String, String?&gt;&gt;

  +getReaction(userID, article)
  +setReaction(userID, article, reaction)
  +trackReactions(userID)
}

class NewsModelImpl {

  -newsRepository: NewsRepository
  -_articles: MutableLiveData&lt;List&lt;Article&gt;&gt;
  +articles: LiveData&lt;List&lt;Article&gt;&gt;
  -_newsBiasMappings: MutableStateFlow&lt;Map&lt;String, String&gt;&gt;

  +startFetchingBiasData()
  +getAllBiasMappings()
  +fetchTopHeadlines()
  +fetchEverythingBySearch(searchQuery)
  +fetchTopHeadlinesByCategory(category)
  +fetchTopHeadlinesByCountry(country)
  +fetchEverythingByDateRange(dateRange)
  +fetchBiasForSource(sourceName, onResult)
  -handleNewsResponse(newsResponse)
}

class SavedArticlesModelImpl {

  -savedArticlesRepository: SavedArticlesRepository
  -_savedArticles: MutableLiveData&lt;List&lt;Article&gt;&gt;
  +savedArticles: LiveData&lt;List&lt;Article&gt;&gt;

  +saveArticle(userID, article)
  +deleteSavedArticle(userID, article)
  +getSavedArticles(userID)
}

class SettingsModelImpl {

  -authRepository: AuthRepository
  -userRepository: UserRepository
  -settingsRepository: SettingsRepository
  -_username: MutableStateFlow&lt;String?&gt;
  +username: StateFlow&lt;String?&gt;
  -_email: MutableStateFlow&lt;String?&gt;
  +email: StateFlow&lt;String?&gt;
  -_numWordsToSummarize: MutableStateFlow&lt;Int&gt;
  +numWordsToSummarize: StateFlow&lt;Int&gt;
  
  +fetchUsername(userId)
  +fetchEmail(userId)
  +fetchNumWordsToSummarize(userId)
  +updateNumWordsToSummarize(userId, newNumWords)
  +logout()
  +deleteAccount(password)
}

class FriendsModelImpl {

  -friendsRepository: FriendsRepository
  -goalsRepository: GoalsRepository
  -_friends: MutableLiveData&lt;List&lt;String&gt;&gt;
  +friends: LiveData&lt;List&lt;String&gt;&gt;
  -_recentlyAddedFriend: MutableStateFlow&lt;String?&gt;
  +recentlyAddedFriend: StateFlow&lt;String?&gt;
  -_searchQuery: MutableStateFlow&lt;String&gt;
  +searchQuery: StateFlow&lt;String&gt;

  +updateSearchQuery(newQuery)
  +fetchFriends(currentUserId)
  +addFriend(currentUserId, friendUsername)
  +removeFriend(currentUserId, friendUsername)
}

class SocialModelImpl {
  -socialRepository: SocialRepository

  -_friendsMap: MutableStateFlow&lt;Map&lt;String, String&gt;&gt;
  -_reactions: MutableStateFlow&lt;List&lt;Reaction&gt;&gt;
  -_searchQuery: MutableStateFlow&lt;String&gt;
  +friendsMap: StateFlow&lt;Map&lt;String, String&gt;&gt;
  +reactions: StateFlow&lt;List&lt;Reaction&gt;&gt;
  +searchQuery: StateFlow&lt;String&gt;
  +filteredReactions: StateFlow&lt;List&lt;Reaction&gt;&gt;

  +updateSearchQuery(newQuery)
  +fetchFriends(userId)
  +fetchFriendsReactions(friendIds)
}

class UserModelImpl {
  -userRepository: UserRepository

  +getCurrentUserId()
}

%%============================
%%   Model To Repository Relationships
%%============================

LoginModelImpl --> AuthRepositoryImpl
RegisterModelImpl --> AuthRepositoryImpl
GoalsModelImpl --> GoalsRepositoryImpl
GoalsModelImpl --> UserRepositoryImpl
CondensedNewsArticleModelImpl --> CondensedNewsArticleRepositoryImpl
CondensedNewsArticleModelImpl --> SettingsRepositoryImpl
HomeModelImpl --> HomeRepositoryImpl
HomeModelImpl --> GoalsRepositoryImpl
NewsModelImpl --> NewsRepositoryImpl
SavedArticlesModelImpl --> SavedArticlesRepositoryImpl
SettingsModelImpl --> AuthRepositoryImpl
SettingsModelImpl --> UserRepositoryImpl
SettingsModelImpl --> SettingsRepositoryImpl
FriendsModelImpl --> FriendsRepositoryImpl
FriendsModelImpl --> GoalsRepositoryImpl
SocialModelImpl --> SocialRepositoryImpl
UserModelImpl --> UserRepositoryImpl

%%============================
%%      SERVICE
%%============================

%%============================
%%      Services
%%============================

class AuthRepositoryImpl {
  -userRepository: UserRepository
  -firestore: FirebaseFirestore
  -auth: FirebaseAuth

  +login(email, password)
  +register(email, username, password, isUsernameTaken, isEmailAlreadyUsed)
  +logout()
  +deleteAccount(userPassword)
  +getLoginState()
}

class GoalsRepositoryImpl {
  -firestore: FirebaseFirestore
  -friendsRepository: FriendsRepository

  -getStartOfDayTimestamp(date)
  -updateStreak(userId)

  +getStreakFlow(userId): Flow&lt;Pair&lt;Int, String&gt;&gt;
  +logArticleRead(userId, article)
  +logReactionAdded(userId)
  +logReactionRemoved(userId)
  +logAddOrRemoveFriend(userId)
  +getMissions(userId): List&lt;Mission&gt;
  +getMissionsFlow(userId): Flow&lt;List&lt;Mission&gt;&gt;
  +updateMissionProgress(userId, missionId, newCount)
  +markMissionComplete(userId, missionId)

  -getFriendCount(userId): Int
  -initializeMissions(userId)
}

class CondensedNewsArticleRepositoryImpl {
  -condensedNewsArticleApiClient: CondensedNewsArticleApiClient

  +getArticleText(url): String
  +summarizeText(text, wordLimit): String
  -truncateText(text, maxLength)
}


class HomeRepositoryImpl {
  -firestore: FirebaseFirestore

  +getReaction(userID, article): String?
  +setReaction(userID, article, reaction): UpdateReactionResult
  +trackReactions(userID, onReactionChanged)
}

class NewsRepositoryImpl {
  -context: Context
  -newsBiasProvider: NewsBiasProvider
  -newsApiClient: NewsApiClient
  -language: String

  +getTopHeadlines(): NewsResponse
  +getEverythingBySearch(searchQuery): NewsResponse
  +getTopHeadlinesByCategory(category): NewsResponse
  +getTopHeadlinesByCountry(country): NewsResponse
  +getEverythingByDateRange(dateRange): NewsResponse
  +startFetchingBiasData()
  +getAllBiasMappings(): StateFlow&lt;Map&lt;String, String&gt;&gt;
  +getBiasForSource(sourceName): String
}

class SavedArticlesRepositoryImpl {
  -firestore: FirebaseFirestore

  +saveArticle(userID, article): Boolean
  +deleteSavedArticle(userID, article): Boolean
  +getSavedArticles(userID, onResult)
}

class SettingsRepositoryImpl {
  -firestore: FirebaseFirestore

  +getNumWordsToSummarize(userId): Int?
  +updateNumWordsToSummarize(userId, newNumWords)
}

class FriendsRepositoryImpl {
  -firestore: FirebaseFirestore

  +addFriend(currentUserID, friendUsername): AddFriendResult
  +removeFriend(currentUserID, friendUsername): Boolean
  +getFriendUsernames(currentUserID, onResult)
  +getFriendCount(currentUserID): Int
}

class SocialRepositoryImpl {
  -firestore: FirebaseFirestore
  -reactionListeners: MutableMap&lt;String, ListenerRegistration&gt;
  -reactionsMap: MutableMap&lt;String, List&lt;Reaction&gt;&gt;

  +getFriends(currentUserID, onResult)
  + getFriendsReactions(friendIDs, onResult)
}

class UserRepositoryImpl {
  -firestore: FirebaseFirestore

  +addUser(user): Boolean
  +isUsernameTaken(username): Boolean
  +reserveUsername(username, uid)
  +initializeUserSettings(userId)
  +getUserById(userId): User?
  +getCurrentUserId(): String?
  +clearUserDataById(userId): Boolean
  -deleteDocumentWithSubcollections(collection, documentId, subcollections)
  -removeUserFromAllFriendsLists(userIdToRemove)
}

%%============================
%%      Service to Service Relationships
%%============================

AuthRepositoryImpl --> UserRepositoryImpl
GoalsRepositoryImpl --> FriendsRepositoryImpl

```


### Component Diagram
**Legend**
- **Service Layer:** Spherical Icon in Component Diagram
- **Presentation Layer:** Rectangles in Component Diagram

```mermaid
  flowchart TD
    A((User)) -->|User Sign Up| Register;
    Article -->|Article Text| CondensedArticle;
    
    id2[(NewsApi)] -->|Article Details| Article;
    id1[(NewsBiasApi)] -->|Publisher Political Bias| Article;
    
    Firebase[(Firebase)] -->|Article Reactions| Reactions;
    Article -->|User Reacts| Reactions;
    Firebase -->|User Details| Register;
    Register -->|User Registers| Login;
    Login -->|User Logs In| UserHomePage;
    UserHomePage -->|Display Article| Article;
    
    
    Firebase -->|User Friends| FriendList;
    FriendList --o|User's Friend's Details| SocialFeed;
    UserHomePage --- SocialFeed;
    Firebase -->|User's Friend's Reaction Details| SocialFeed;

    Firebase -->|Saved Articles Details| SavedArticles;
    UserHomePage ---|User Views Saved Articles| SavedArticles;
    Article -->|Article Saved| SavedArticles;
    
    Firebase -->|User Streak| UserGoals;
    UserHomePage --- UserGoals;
```