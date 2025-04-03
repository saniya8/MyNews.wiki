Class Diagram
```mermaid
  graph TD;
      A-->B;
      A-->C;
      B-->D;
      C-->D;
```

Component Diagram
```mermaid
---
config:
      theme: redux
---
flowchart TD
    A@{ shape: circle, label: "User" } -->|User Sign Up| Register
    Article -->|Article Text| CondensedArticle
    id3[(Firebase)]
    id2[(NewsApi)] -->|Article Details| Article
    id1[(NewsBiasApi)] -->|Publisher Political Bias| Article
    
    id3[(Firebase)] -->|Article Reactions| Reactions
    Article -->|User Reacts| Reactions
    id3[(Firebase)] -->|User Details| Register
    Register -->|User Registers| Login
    Login -->|User Logs In| UserHomePage
    UserHomePage -->|Display Article| Article
    
    
    id3[(Firebase)] -->|User Friends| FriendList
    FriendList --o|User's Friend's Details| SocialFeed
    UserHomePage --- SocialFeed
    id3[(Firebase)] -->|User's Friend's Reaction Details| SocialFeed

    id3[(Firebase)] -->|Saved Articles Details| SavedArticles
    UserHomePage ---|User Views Saved Articles| SavedArticles
    Article -->|Article Saved| SavedArticles
    
    id3[(Firebase)] -->|User Streak| UserGoals
    UserHomePage --- UserGoals
    
```