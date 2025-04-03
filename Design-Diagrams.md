### Class Diagram
```mermaid
  graph TD;
      A-->B;
      A-->C;
      B-->D;
      C-->D;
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