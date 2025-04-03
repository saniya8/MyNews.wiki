### Class Diagram
```mermaid
  classDiagram
        User --> Friends;
        User --> Saved_Articles;
        User --> Reactions;
        User --> Goals;
        Saved_Articles --> Article;
        Article *-- Source;
        Article *-- Condensed_Article;
        Article o-- Publisher;
        Publisher *-- News_Bias_Response;
        Goals *-- Streak;
        class User {
            String email;
            String username;
            String uid;
            Boolean loggedIn;

            +isUsernameTaken(user)  Boolean;
            +addUser(username) Boolean;
            +reserveUsername(username) Boolean;
            +getUserById(userId) User?;
            +deleteUserById(userId) Boolean;
            +getCurrentUserId(userId) User?;
        }
        class Friends {
            String username;
            Int timestamp;

            +addFriend(currentUserID, isFriendNotFound) AddFriendState;
            +removeFriend(currentUserID, friendUsername) Boolean;
            +getFriendUsernames(currentUserID, onResult);
        }
        class Saved_Articles {
            +List<Article> articles;
            +saveArticle(UserID, article) Boolean;
            +deleteSavedArticle(userID, article) Boolean;
            +getSavedArticles(userID, onResult);
        }
        class Article {
            String author;
            String content;
            String description;
            String publishedAt;
            Source source;
            String title;
            String url;
            String urlToImage;
        }
        class Condensed_Article {
          +getArticleText(url) String;
          +summarizeText(text, wordLimit) String;
        }
        class Publisher {
          String allsides_url;
          String media_bias_rating;
          String source;
          String source_type;
          String source_url;
        }
        class News_Bias_Response {
            +List<AllSidesData> allsides_media_bias_rating;
        }
        class Source {
          String id;
          String name;
        }
        class Reactions {
          String userId;
          Article article;
          String reaction;
          Long timestamp;

          +getUserID() string;
        }
        class Goals {
          Streak streak;

          +List<Article> activity;
          +logArticleRead(userId, article);
          +getStreak(userId) Int;
          +updateStreak(userId);
          +getStreakFlow(userId) Flow<Pair<Int, String>>;
        }
        class Streak {
          Int streak;
          String lastReadDate;
        }
        class Settings_View_Model {
            AuthRepository authRepository;
            UserRepository userRepository;

            +logout();
            +getWordLimit() Int;
        }
        class Register_View_Model {
            validateRegisterInputUseCase validateRegisterInputUseCase;
            AuthRepository authRepository;

            +onEmailInputChange(newValue) Unit;
            +onUsernameInputChange(newValue) Unit;
            +onPasswordInputChange(newValue) Unit;
            +onPasswordRepeatedInputChange(newValue) Unit;
            +onToggleVisualTransformationPassword() Unit;
            +onToggleVisualTransformationPasswordRepeated() Unit;
            +onRegisterClick() Unit;

            -checkInputValidation();
            -processInputValidationType(type);
        }
        class Login_View_Model {
            alidateLoginInputUseCase validateLoginInputUseCase;
            AuthRepository authRepository;
            
            +onEmailInputChange(newValue);
            +onPasswordInputChange(newValue);
            +onToggleVisualTransformation();
            +onLoginClick();

            -checkInputValidation();
            -processInputValidationType(type);
        }
        class Friends_View_Model {
            UserRepository userRepository;
            FriendRepository socialRepository;
            
            +updateSearchQuery(newQuery);
            +fetchFriends();
            +addFriend(frindUsername);
            +removeFriend(friendUsername);
        }
        class Social_View_Model {
            UserRepository userRepository;
            SocialRepository socialRepository;

             +updateSearchQuery(newQuery);
             +fetchFriends();
             +fetchFriendsReactions(friendIds);
        }
        class Home_View_Model {
            UserRepository userRepository;
            HomeRepository homeRepository;

            +fetchReaction(article, onResult);
            +updateReaction(article, reaction);

        }
        class News_View_Model {
            NewsRepository newsRepository;

            +fetchTopHeadlines(forceFetch);
            +fetchTopHeadlinesByCategory(category);
            +fetchEverythingBySearch(searchQuery);
            +fetchBiasForSource(sourceName, onResult);
        }
        class Saved_Articles_View_Model {
            UserRepository userRepository;
            SavedArticleRepository savedArticleRepository;

            +saveArticle(article);
            +deleteSavedArticle(article);
            +fetchSavedArticle();
        }
        class Condensed_Article_View_Model {
            CondensedNewsArticleRepository condensedNewsArticleRepository;

            +fetchArticleText(url);
            +fetchSummarizedText(url, text, wordLimit);
            +clearCondensedArticleState();
            +clearSummarizedText();
            +clearArticleText();
        }
        class Goals_View_Model {
            GoalsRepository goalsRepository;
            Userrepository userRepository;

            +logArticleRead(article);

            -fetchStreak();
        }
        Goals_View_Model <.. Goals;
        Register_View_Model <.. User;
        Login_View_Model <.. User;
        Home_View_Model <.. User;
        News_View_Model <.. User;
        Saved_Articles_View_Model <.. Saved_Articles;
        Condensed_Article_View_Model <.. Condensed_Article;
        Settings_View_Model <.. User;
        Friends_View_Model <.. Friends;
        Social_View_Model <.. Reactions;
        class User_Repository {
            FirebaseFirestore firestore;
            +addUser(user) Boolean;
            +isUsernameTaken(username) Boolean;
            +reserveUsername(username, uid);
            +getUserById(userId) User;
            +getCurrentUserId() String;
            +deleteUserById(userId) Boolean;
        }
        class Auth_Repository {
            UserRepository userRepository;
            FirebaseFirestore firestore;
            FirebaseAuth auth;
            +login(email, password) Boolean;
            +register(email, username, password, isUsernameTaken, isEmailAlreadyUsed) Boolean;
            +logout() Boolean;
            +deleteAccount(userPassword) DeleteAccountResult;
            +getLoginState() Boolean;
        }        
        class Friends_Repository {
            FirebaseFirestore firestore;
            +addFriend(currentUserID, friendUsername, isFriendNotFound) AddFriendState;
            +removeFriend(currentUserID, friendUsername) Boolean;
            +getFriendUsername(currentUserID, onResult);
        }
        class Social_Repository {
            FirebaseFirestore firestore;
            +getFriendIds(currentUserID, onResult);
            +getFriendIdsAndUsernames(currentUserID, onResult);
            +getFriendsReactions(friendIDs, onResult);
            +getFriends(currentUserID, onResult);
        }
        class Home_Repository {
            FirebaseFirestore firestore;
            +getReaction(userID, article) String;
            +setReaction(userID, article, reaction);
            +trackReactions(userID, onReactionChanged);
        }
        class News_Repository {
            Context context;
            +getTopHeadlines() NewsResponse;
            +getTopHeadlinesByCategory(category) NewsResponse;
            +getEverythingBySearch(searchQuery) NewsResponse;
            +startFetchingBiasData();
            +getAllBiasMappings() StateFlow<Map<String, String>>;
            +getBiasForSource(sourceName) String;
        }
        class Saved_Articles_Repository {
            FirebaseFirestore firestore;
            +saveArticle(userID, article) Boolean;
            +deleteSavedArticle(userID, article) Boolean;
            +getSavedArticle(userID, onResult);
        }
        class Condensed_Article_Repository {
            +getArticletext(url) String;
            +summarizeText(text, wordLimit) String;
        }
        class Goals_Repository {
            FirebaseFirestore firestore;
            +logArticleRead(userId, article);
            +getStreak(userId) Int;
            +updateStreak(userId);
            +getStreakFlow(userId) Flow<Pair<Int, String>>;
        }
        User_Repository <.. Register_View_Model;
        Auth_Repository <.. Login_View_Model;
        Auth_Repository <.. Register_View_Model;
        Friends_Repository <.. Friends_View_Model;
        Home_Repository <.. Home_View_Model;
        News_Repository <.. News_View_Model;
        User_Repository <.. Home_View_Model;
        Saved_Articles_Repository <.. Saved_Articles_View_Model;
        User_Repository <.. Saved_Articles_View_Model;
        Condensed_Article_Repository <.. Condensed_Article_View_Model;
        Goals_Repository <.. Goals_View_Model;
        User_Repository <.. Goals_View_Model;
        Social_Repository <.. Social_View_Model;
        User_Repository <.. Social_View_Model;
        User_Repository <.. Settings_View_Model;
        Auth_Repository <.. Settings_View_Model;
```

### Component Diagram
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