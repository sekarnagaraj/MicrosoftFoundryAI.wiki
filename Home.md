//checked if Foundry Local is Installed

using Betalgo.Ranul.OpenAI.ObjectModels.RealtimeModels;
using Betalgo.Ranul.OpenAI.ObjectModels.RequestModels;
using Microsoft.AI.Foundry.Local; //For Foundry Local
using Microsoft.Extensions.AI;
using Microsoft.Extensions.Logging;
using System.Diagnostics;
using ChatMessage = Betalgo.Ranul.OpenAI.ObjectModels.RequestModels.ChatMessage; //ForProcess

string packageId = "Microsoft.FoundryLocal";

#region Install Microsoft.FoundryLocal
using (Process process = new())
{
    process.StartInfo = new ProcessStartInfo
    {
        FileName = "winget",
        Arguments = $"list --id={packageId}",
        RedirectStandardOutput = true,
        UseShellExecute = false,
        CreateNoWindow = true,
    };
    process.Start();
    string output = process.StandardOutput.ReadToEnd();
    process.WaitForExit();
    if (output.Contains(packageId))
    {
        Console.WriteLine($"{packageId} is installed.");
    }
    else
    {
        Console.WriteLine($"{packageId} installing.");
        using Process installFoundryLocal = new()
        {
            StartInfo = new ProcessStartInfo
            {
                FileName = "winget",
                Arguments = $"install {packageId} --accept-package-agreements --accept-source-agreements --silent",
                UseShellExecute = false,
                CreateNoWindow = true,
            }
        };

        installFoundryLocal.Start();
        installFoundryLocal.WaitForExit();
    }
}
#endregion

#region Get an instance of FoundryLocalManager with logging

// Logger setup
using var loggerFactory = LoggerFactory.Create(builder =>
{
    builder.SetMinimumLevel(Microsoft.Extensions.Logging.LogLevel.Information);
});
var logger = loggerFactory.CreateLogger<Program>();


// GetCatalogAsync needs FoundryLocalManager to be initialized first
await FoundryLocalManager.CreateAsync(
        new Configuration() { AppName = "ZeroToFirstAgent" },
        logger
        );

var mgr = FoundryLocalManager.Instance;
var catalog= await mgr.GetCatalogAsync();

// List available models
Console.WriteLine("Available models for your hardware:");
var models = await catalog.ListModelsAsync();
foreach (var availableModel in models)
{
    foreach (var variant in availableModel.Variants)
    {
        Console.WriteLine($"  - Alias: {variant.Alias} (Id: {string.Join(", ", variant.Id)})");
    }
}

var modelAlias = "qwen2.5-0.5b";
Console.WriteLine($"\nCreating agent with model alias: {modelAlias}");
var model = await catalog.GetModelAsync(modelAlias) ?? throw new Exception("Model not found");

Console.WriteLine($"Is Model Cached: {await model.IsCachedAsync()}");

await model.DownloadAsync(progressPercentage =>
{
    Console.WriteLine($"Download progress: {progressPercentage:F2}%");
    if (progressPercentage >= 100f)
    {
        Console.WriteLine("Download completed.");
    }
});

await model.LoadAsync();

CancellationToken ct = new CancellationToken();

var chatClient = await model.GetChatClientAsync();
List<ChatMessage> messages = new()
{
    new ChatMessage 
        { 
            Role = "user", 
            Content = "Explain the theory of relativity in simple terms." 
        }
};

var streamingResponse  = chatClient.CompleteChatStreamingAsync(messages, ct);

await foreach(var chunk in streamingResponse)
{
    Console.Write(chunk.Choices[0].Message.Content);
    Console.Out.Flush();
}

// Tidy up - unload the model
await model.UnloadAsync();
#endregion

