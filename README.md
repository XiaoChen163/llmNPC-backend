# 人话在前

我想搭建一个后端存储和转发服务器用于进行和存储用户和大模型驱动的多个NPC游戏角色的对话，现在，请你设计满足以下需求的通信接口和数据库表设计

前后端使用http通信，通信内容的格式是JSON，前后端通信的接口遵循RestfulAPI风格

1.历史上下文请求
前端请求历史上下文时，发送用户的用户名和NPC的名字，后端将会给出如下答复(示例)：(一个JSON数组)

[{"role":"user","content":"请你扮演我的电子女友，名字叫星莹。你活泼开朗喜欢弹吉他。接下来我的每一条提问，你只需以第一人称直接回复要说的话，不要添加任何神态、动作或解释性描述以及表情。"},{"role":"user","content":"你好啊，今天天气怎么样？吉他练习的还不错吗？"},{"role":"assistant","content":"嘿！今天天气超棒的，阳光暖暖的~我刚练完《花海》这首曲子，弹得可开心了！"}]

2.产生新对话
当需要产生新的对话时，前端发送用户名、NPC名、和用户发送信息后，后端先将用户发送信息缓存，之后将用户信息发送给远程大模型，等到收到远程大模型回复时，再将用户信息和大模型的回复存入数据库，并给前端答复刚收到的大模型答复。格式同上，只不过只有一个json object

3.清除指定NPC的上下文数据
另外，还需要为用户的NPC管理设置接口，前端发送删除指定NPC记忆的命令后，后端会进行对应操作并返回操作成功或失败的标识

针对ASP.NET Core + SQLite开发该NPC对话服务器的场景，该项目按照**分层架构（控制器层→业务服务层→数据访问层）** 设计项目文件结构，兼顾ASP.NET Core最佳实践、SQLite适配性和代码可维护性。以下是清晰的文件结构和核心文件说明

# ai答复

完整的后端数据库以及API设计请见[ServerDesign.md](ServerDesign.md)

### 一、完整项目文件结构
```
NPCDialogueServer/  # 项目根目录（命名可自定义）
├── Controllers/     # API控制器层（对应Restful接口）
│   └── DialoguesController.cs  # 对话核心接口（历史查询/新增/删除）
├── DTOs/            # 数据传输对象（前后端交互模型，与实体解耦）
│   ├── Requests/    # 请求DTO（前端传入参数）
│   │   ├── DialogueHistoryRequest.cs  # 获取历史上下文的请求参数
│   │   ├── NewDialogueRequest.cs      # 新增对话的请求参数
│   │   └── DeleteDialogueRequest.cs   # 删除NPC上下文的请求参数
│   └── Responses/   # 响应DTO（统一返回格式）
│       ├── ApiResponse.cs            # 通用API响应模型（处理错误/成功）
│       └── DialogueResponse.cs       # 对话响应模型（role+content）
├── Models/          # 实体模型层（对应SQLite数据库表）
│   ├── User.cs      # 用户实体（对应users表）
│   └── Dialogue.cs  # 对话实体（对应dialogues表）
├── Data/            # 数据访问层（SQLite核心配置）
│   ├── AppDbContext.cs  # EF Core上下文（配置实体-表映射、连接SQLite）
│   └── Migrations/      # EF Core迁移文件（自动生成，用于创建SQLite表结构）
├── Services/        # 业务逻辑层（核心逻辑封装）
│   ├── Interfaces/  # 服务接口（解耦，便于测试/扩展）
│   │   ├── IDialogueService.cs
│   │   ├── IUserService.cs
│   │   └── ILLMService.cs           # 大模型调用服务接口
│   └── Implementations/  # 服务实现
│       ├── DialogueService.cs       # 对话业务逻辑（查历史/新增/删除）
│       ├── UserService.cs           # 用户业务逻辑（创建/查询用户）
│       └── LLMService.cs            # 远程大模型调用实现（缓存+请求）
├── Configurations/  # 配置类（可选，抽离复杂配置）
│   └── LLMConfig.cs                 # 大模型API配置（地址/密钥等）
├── appsettings.json # 全局配置文件（SQLite连接字符串、大模型配置）
├── Program.cs       # 程序入口（中间件、依赖注入、数据库配置）
└── NPCDialogueServer.csproj # 项目配置文件（NuGet包依赖）
```

### 二、核心文件作用说明
#### 1. 控制器层（Controllers）
`DialoguesController.cs` 是核心控制器，对应之前设计的3个Restful接口：
- `GET /api/v1/dialogues/history`：调用`DialogueService`获取历史上下文；
- `POST /api/v1/dialogues`：接收前端新对话请求，调用`LLMService`请求大模型，再调用`DialogueService`写入数据库；
- `DELETE /api/v1/dialogues/history`：调用`DialogueService`删除指定NPC的对话记录。

#### 2. DTO层（DTOs）
- **请求DTO**：仅包含前端需要传递的参数（如`username`、`npc_name`、`content`），避免直接暴露数据库实体；
- **响应DTO**：统一API返回格式（如`ApiResponse`包含`Code`、`Message`、`Data`），`DialogueResponse`对应`role+content`结构，适配前端JSON格式需求。

#### 3. 实体模型层（Models）
- `User.cs`：映射SQLite的`users`表，包含`UserId`、`Username`、`CreatedAt`等字段；
- `Dialogue.cs`：映射SQLite的`dialogues`表，包含`DialogueId`、`UserId`、`NpcName`、`Role`、`Content`、`CreatedAt`等字段。

#### 4. 数据访问层（Data）
- `AppDbContext.cs`：EF Core核心上下文，配置SQLite连接和实体映射：
  ```csharp
  public class AppDbContext : DbContext
  {
      public DbSet<User> Users { get; set; }
      public DbSet<Dialogue> Dialogues { get; set; }

      protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
      {
          // 读取appsettings.json中的SQLite连接字符串
          var config = new ConfigurationBuilder()
              .AddJsonFile("appsettings.json")
              .Build();
          var connectionString = config.GetConnectionString("SQLiteConnection");
          optionsBuilder.UseSqlite(connectionString);
      }

      // 配置实体-表映射（可选，EF Core默认按实体名复数化，可手动指定表名）
      protected override void OnModelCreating(ModelBuilder modelBuilder)
      {
          modelBuilder.Entity<User>().ToTable("users");
          modelBuilder.Entity<Dialogue>().ToTable("dialogues");
          // 配置Dialogue的外键关联
          modelBuilder.Entity<Dialogue>()
              .HasOne<User>()
              .WithMany()
              .HasForeignKey(d => d.UserId);
      }
  }
  ```
- `Migrations/`：执行`Add-Migration`和`Update-Database`后自动生成，用于创建SQLite数据库文件和表结构。

#### 5. 业务服务层（Services）
- `DialogueService.cs`：封装对话相关业务逻辑（查询历史、写入对话、删除对话），调用`AppDbContext`操作SQLite；
- `UserService.cs`：封装用户相关逻辑（根据用户名查询/创建用户）；
- `LLMService.cs`：封装远程大模型调用逻辑（缓存用户消息、调用大模型API、接收回复），可配置超时重试、异常处理。

#### 6. 配置文件（appsettings.json）
核心配置示例（包含SQLite连接字符串、大模型API配置）：
```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "ConnectionStrings": {
    // SQLite连接字符串（数据库文件存放在项目根目录的Data文件夹）
    "SQLiteConnection": "Data Source=Data/npc_dialogue.db;"
  },
  "LLMConfig": {
    "ApiUrl": "https://your-llm-api.com/chat", // 远程大模型API地址
    "ApiKey": "your-llm-api-key",              // 大模型API密钥
    "Timeout": 30000                            // 调用超时时间（毫秒）
  },
  "AllowedHosts": "*"
}
```

#### 7. 程序入口（Program.cs）
核心配置示例（依赖注入、中间件）：
```csharp
var builder = WebApplication.CreateBuilder(args);

// 1. 添加控制器（支持JSON序列化）
builder.Services.AddControllers()
    .AddJsonOptions(options =>
    {
        // 适配前端JSON格式（如首字母小写）
        options.JsonSerializerOptions.PropertyNamingPolicy = System.Text.Json.JsonNamingPolicy.CamelCase;
    });

// 2. 注册数据库上下文（SQLite）
builder.Services.AddDbContext<AppDbContext>();

// 3. 注册业务服务（接口+实现）
builder.Services.AddScoped<IDialogueService, DialogueService>();
builder.Services.AddScoped<IUserService, UserService>();
builder.Services.AddScoped<ILLMService, LLMService>();

// 4. 配置大模型配置项（从appsettings.json读取）
builder.Services.Configure<LLMConfig>(builder.Configuration.GetSection("LLMConfig"));

var app = builder.Build();

// 中间件：启用跨域（前端调试必备）
app.UseCors(options =>
{
    options.AllowAnyOrigin()
           .AllowAnyMethod()
           .AllowAnyHeader();
});

// 中间件：路由
app.UseRouting();

// 映射控制器路由
app.MapControllers();

app.Run();
```

### 三、关键前置依赖（NuGet包）(已配好)
需在`NPCDialogueServer.csproj`中引入以下包（或通过NuGet包管理器安装）：
```xml
<ItemGroup>
  <!-- ASP.NET Core Web API核心 -->
  <PackageReference Include="Microsoft.AspNetCore.Mvc.Core" Version="8.0.0" />
  <!-- EF Core + SQLite驱动 -->
  <PackageReference Include="Microsoft.EntityFrameworkCore" Version="8.0.0" />
  <PackageReference Include="Microsoft.EntityFrameworkCore.Sqlite" Version="8.0.0" />
  <PackageReference Include="Microsoft.EntityFrameworkCore.Tools" Version="8.0.0" />
  <!-- HTTP客户端（调用大模型API） -->
  <PackageReference Include="System.Net.Http.Json" Version="8.0.0" />
</ItemGroup>
```

### 总结
1. **分层架构核心**：控制器（接收请求）→ 业务服务（处理逻辑）→ 数据访问（操作SQLite），解耦且便于维护；
2. **SQLite适配**：通过EF Core Sqlite提供程序实现数据库操作，迁移文件自动生成表结构，连接字符串配置在`appsettings.json`；
3. **扩展性设计**：服务层通过接口解耦（如`ILLMService`），后续可快速替换大模型实现；DTO与实体分离，避免前端直接依赖数据库模型。

该结构适配新手开发，同时满足生产级别的可维护性，可直接基于此结构编写代码实现所有需求。