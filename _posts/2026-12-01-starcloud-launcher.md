---
title: "评StarCloud Launcher"
date: 2026-12-02 09:16:00 +0800
tags: [c#, dotnet, chinese]
description: >-
  初步分析StarCloud MineCraft启动器
---

# 读前看我

> 星眇 bjm 您别急着跟我打 copyright strike，我有我的学业，也不想把时间全花在这种无聊对抗上面。你要觉得我这篇文章算丢零日漏洞或者损害你名誉，请您严肃退网并wipe StarCloud launcher（网站已存档欢迎大狗叫archive.org），谢谢喵！

<img src="/assets/media/scl-archived.png" alt="Why" title="Archived starcloud launcher website with outlinks"/>

<!--
本文为a114请假一天在家摆烂写的高雅文章，好吧其实请假的不去的前一天晚上也熬夜写了点。
-->

先看官网 https://starcloudfur.cn/ 星云毛点中国。可以看到高雅的官网没有smooth scrolling使我的鼠标滚轮滚下一段就弹一下它那个h1 text。

点开一个站内链接还有Fade in动画，假设每个动画耗时250毫秒加载那么你点四次就恭喜你浪费了人生中的一秒在一坨AI slop（数字泔水）上。

下载了它们的“便携版.zip”，很明显`91,978,827`bytes的zip包根本算不上什么便携东西。

解压缩后，经过我耗时1宇宙寿命的寻找，我终于在一摩尔个dotnet库文件中找到了启动器本体`Starcloud.App.exe`。
他妈的你们这群傻福瑞就不会在根目录创建个`一键启动.bat`然后再把你的单页户口本上的人的粪便山dotnet文件都放在zip内的子文件夹吗？

<img src="/assets/media/a-billion-files.jpg" alt="a" title="Bundled a billion files"/>

启动后发现它能够正常找到我在`JAVA_HOME`内注册的Java。

于是我开始ILSpy`Starcloud.App.dll`，发现它的Java检测逻辑简直不像人写的。

```csharp
// Starcloud.Core, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null
// Starcloud.Core.Services.JavaService
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Formats.Tar;
using System.IO;
using System.IO.Compression;
using System.Linq;
using System.Net.Http;
using System.Text.Json;
using System.Text.RegularExpressions;
using System.Threading;
using System.Threading.Tasks;
using Starcloud.Core.Services;

public sealed class JavaService
{
	private readonly DownloadService _downloader;

	private static readonly string[] RegistryJavaRoots = new string[11]
	{
		"SOFTWARE\\JavaSoft", "SOFTWARE\\Eclipse Adoptium", "SOFTWARE\\Eclipse Foundation", "SOFTWARE\\Microsoft\\JDK", "SOFTWARE\\Azul Systems\\Zulu", "SOFTWARE\\Amazon Corretto", "SOFTWARE\\BellSoft", "SOFTWARE\\SapMachine", "SOFTWARE\\IBM\\Semeru", "SOFTWARE\\GraalVM",
		"SOFTWARE\\AdoptOpenJDK"
	};

	private static readonly string[] RegistryHives = new string[2] { "HKLM", "HKCU" };

	private static readonly string[] JavaInstallRoots = new string[19]
	{
		"%ProgramFiles%\\Java", "%ProgramFiles(x86)%\\Java", "%ProgramFiles%\\Eclipse Adoptium", "%ProgramFiles%\\Eclipse Foundation", "%ProgramFiles%\\Microsoft", "%ProgramFiles%\\Zulu", "%ProgramFiles%\\Azul Systems\\Zulu", "%ProgramFiles%\\Amazon Corretto", "%ProgramFiles%\\BellSoft", "%ProgramFiles%\\SapMachine",
		"%ProgramFiles%\\IBM\\Semeru", "%ProgramFiles%\\AdoptOpenJDK", "%ProgramFiles%\\GraalVM", "%ProgramFiles%\\Common Files\\Oracle\\Java", "%ProgramFiles%\\Android", "%LOCALAPPDATA%\\Programs\\Eclipse Adoptium", "%LOCALAPPDATA%\\Programs\\Java", "%LOCALAPPDATA%\\Programs\\Android", "%USERPROFILE%\\.jdks"
	};

	private static readonly string[] DirectJavaHomes = new string[3] { "%ProgramFiles%\\Android\\Android Studio\\jbr", "%LOCALAPPDATA%\\Programs\\Android Studio\\jbr", "%ProgramFiles%\\Java\\jdk-21" };

	private static readonly string[] JavaFolderKeywords = new string[16]
	{
		"java", "jdk", "jre", "jvm", "jbr", "temurin", "zulu", "corretto", "adoptium", "adoptopenjdk",
		"graalvm", "sapmachine", "semeru", "bellsoft", "liberica", "dragonwell"
	};

	public JavaService(DownloadService downloader)
	{
		_downloader = downloader;
	}

	public async Task<List<JavaRuntime>> ListRuntimesAsync(CancellationToken ct = default(CancellationToken), string? officialRuntimeDir = null)
	{
		TaskCenterService taskCenter = TaskCenterService.Instance;
		AppTask scanTask = taskCenter.Begin("搜索 Java");
		taskCenter.Update(scanTask, null, "扫描已下载 / 官方 / 系统 Java");
		try
		{
			return await ListRuntimesCoreAsync(ct, officialRuntimeDir);
		}
		finally
		{
			taskCenter.Complete(scanTask, "扫描完成");
		}
	}

	private async Task<List<JavaRuntime>> ListRuntimesCoreAsync(CancellationToken ct = default(CancellationToken), string? officialRuntimeDir = null)
	{
		List<JavaRuntime> result = new List<JavaRuntime>();
		HashSet<string> seen = new HashSet<string>(StringComparer.OrdinalIgnoreCase);
		LauncherPaths.EnsureDataDir();
		string[] array = SafeEnumerateDirectories(LauncherPaths.JavaDir);
		foreach (string dir in array)
		{
			string exe = Path.Combine(dir, "bin", PlatformInfo.JavaExeName);
			if (File.Exists(exe) && seen.Add(NormalizeExe(exe)))
			{
				string major = Path.GetFileName(dir);
				string version = (await GetJavaVersionStringAsync(exe, ct)) ?? ("Java " + major);
				result.Add(new JavaRuntime(exe, int.TryParse(major, out var m) ? m : 0, version, Is64Bit: true, "launcher"));
			}
		}
		foreach (string root in RuntimeSearchRoots(officialRuntimeDir))
		{
			foreach (string exe2 in EnumerateChildJavaExes(root))
			{
				await AddAsync(exe2, "official");
			}
		}
		string pathVar = Environment.GetEnvironmentVariable("PATH") ?? "";
		array = pathVar.Split(Path.PathSeparator, StringSplitOptions.RemoveEmptyEntries);
		foreach (string entry in array)
		{
			foreach (string exe3 in JavaExesIn(entry.Trim().Trim('"')))
			{
				await AddAsync(exe3, "system");
			}
		}
		string javaHome = Environment.GetEnvironmentVariable("JAVA_HOME");
		if (!string.IsNullOrWhiteSpace(javaHome))
		{
			foreach (string exe4 in JavaExesIn(javaHome))
			{
				await AddAsync(exe4, "system");
			}
		}
		if (OperatingSystem.IsWindows())
		{
			foreach (string home in await QueryRegistryJavaHomesAsync())
			{
				foreach (string exe5 in JavaExesIn(home))
				{
					await AddAsync(exe5, "system");
				}
			}
			foreach (string root2 in ExpandJavaInstallRoots())
			{
				foreach (string exe6 in EnumerateChildJavaExes(root2))
				{
					await AddAsync(exe6, "system");
				}
			}
			foreach (string exe7 in EnumerateDriveJavaExes())
			{
				await AddAsync(exe7, "system");
			}
		}
		else
		{
			foreach (string home2 in EnumerateUnixJavaHomes())
			{
				foreach (string exe8 in JavaExesIn(home2))
				{
					await AddAsync(exe8, "system");
				}
			}
		}
		return result;
		async Task AddAsync(string text, string source)
		{
			if (!ct.IsCancellationRequested && seen.Add(NormalizeExe(text)))
			{
				string version2 = await GetJavaVersionStringAsync(text, ct);
				if (version2 != null)
				{
					int major2 = ParseMajorVersion(version2);
					if (major2 > 0)
					{
						result.Add(new JavaRuntime(text, major2, version2, Is64Bit: true, source));
					}
				}
			}
		}
	}

	private static IEnumerable<string> RuntimeSearchRoots(string? gameRuntimeDir)
	{
		if (!string.IsNullOrWhiteSpace(gameRuntimeDir))
		{
			yield return gameRuntimeDir;
		}
		string dotMc = PlatformInfo.DefaultDotMinecraft;
		if (!string.IsNullOrWhiteSpace(dotMc))
		{
			yield return Path.Combine(dotMc, "runtime");
		}
	}

	private static IEnumerable<string> EnumerateUnixJavaHomes()
	{
		if (OperatingSystem.IsMacOS())
		{
			string[] array = SafeEnumerateDirectories("/Library/Java/JavaVirtualMachines");
			foreach (string jvm in array)
			{
				yield return Path.Combine(jvm, "Contents", "Home");
			}
			string userJvm = Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.UserProfile), "Library", "Java", "JavaVirtualMachines");
			array = SafeEnumerateDirectories(userJvm);
			foreach (string jvm2 in array)
			{
				yield return Path.Combine(jvm2, "Contents", "Home");
			}
			array = SafeEnumerateDirectories("/opt/homebrew/opt");
			for (int i = 0; i < array.Length; i++)
			{
				yield return array[i];
			}
		}
		else
		{
			string[] array = SafeEnumerateDirectories("/usr/lib/jvm");
			for (int i = 0; i < array.Length; i++)
			{
				yield return array[i];
			}
			array = SafeEnumerateDirectories("/opt");
			for (int i = 0; i < array.Length; i++)
			{
				yield return array[i];
			}
			string sdkman = Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.UserProfile), ".sdkman", "candidates", "java");
			array = SafeEnumerateDirectories(sdkman);
			for (int i = 0; i < array.Length; i++)
			{
				yield return array[i];
			}
		}
	}

	private static IEnumerable<string> JavaExesIn(string? dir)
	{
		if (!string.IsNullOrWhiteSpace(dir))
		{
			string bin = Path.Combine(dir, "bin", PlatformInfo.JavaExeName);
			if (File.Exists(bin))
			{
				yield return bin;
			}
			string direct = Path.Combine(dir, PlatformInfo.JavaExeName);
			if (File.Exists(direct))
			{
				yield return direct;
			}
		}
	}

	private static IEnumerable<string> EnumerateChildJavaExes(string? root)
	{
		string[] array = SafeEnumerateDirectories(root);
		foreach (string dir in array)
		{
			foreach (string item in JavaExesIn(dir))
			{
				yield return item;
			}
		}
	}

	private static string[] SafeEnumerateDirectories(string? root)
	{
		if (string.IsNullOrWhiteSpace(root) || root.Contains('%') || !Directory.Exists(root))
		{
			return Array.Empty<string>();
		}
		try
		{
			return Directory.GetDirectories(root);
		}
		catch
		{
			return Array.Empty<string>();
		}
	}

	private static IEnumerable<string> EnumerateDriveJavaExes()
	{
		DriveInfo[] drives;
		try
		{
			drives = DriveInfo.GetDrives();
		}
		catch
		{
			yield break;
		}
		DriveInfo[] array = drives;
		foreach (DriveInfo drive in array)
		{
			string root;
			try
			{
				if (drive.DriveType != DriveType.Fixed || !drive.IsReady)
				{
					continue;
				}
				root = drive.RootDirectory.FullName;
				goto IL_0083;
			}
			catch
			{
			}
			continue;
			IL_0083:
			string[] array2 = SafeEnumerateDirectories(root);
			foreach (string dir in array2)
			{
				string name = Path.GetFileName(dir);
				if (!JavaFolderKeywords.Any((string k) => name.Contains(k, StringComparison.OrdinalIgnoreCase)))
				{
					continue;
				}
				foreach (string item in JavaExesIn(dir))
				{
					yield return item;
				}
				foreach (string item2 in EnumerateChildJavaExes(dir))
				{
					yield return item2;
				}
			}
		}
	}

	private static IEnumerable<string> ExpandJavaInstallRoots()
	{
		foreach (string item in JavaInstallRoots.Concat(DirectJavaHomes))
		{
			string path = Environment.ExpandEnvironmentVariables(item);
			if (!path.Contains('%'))
			{
				yield return path;
			}
		}
	}

	private static string NormalizeExe(string exe)
	{
		try
		{
			string full = Path.GetFullPath(exe);
			return File.ResolveLinkTarget(full, returnFinalTarget: true)?.FullName ?? full;
		}
		catch
		{
			return exe;
		}
	}

	private static async Task<IReadOnlyList<string>> QueryRegistryJavaHomesAsync()
	{
		List<Task<string>> queries = new List<Task<string>>();
		string[] registryJavaRoots = RegistryJavaRoots;
		foreach (string root in registryJavaRoots)
		{
			string[] registryHives = RegistryHives;
			foreach (string hive in registryHives)
			{
				queries.Add(RunRegQueryAsync(hive + "\\" + root));
			}
		}
		List<string> homes = new List<string>();
		registryJavaRoots = await Task.WhenAll(queries);
		foreach (string output in registryJavaRoots)
		{
			if (output == null)
			{
				continue;
			}
			foreach (string value in ParseRegStringValues(output))
			{
				if (LooksLikeJavaHome(value))
				{
					homes.Add(value);
				}
			}
		}
		return homes;
	}

	private static async Task<string?> RunRegQueryAsync(string key)
	{
		_ = 1;
		try
		{
			ProcessStartInfo psi = new ProcessStartInfo
			{
				FileName = "reg.exe",
				Arguments = "query \"" + key + "\" /s",
				UseShellExecute = false,
				RedirectStandardOutput = true,
				RedirectStandardError = true,
				CreateNoWindow = true
			};
			using Process p = Process.Start(psi);
			string stdout = await p.StandardOutput.ReadToEndAsync();
			await p.WaitForExitAsync();
			return (p.ExitCode == 0) ? stdout : null;
		}
		catch
		{
			return null;
		}
	}

	private static IEnumerable<string> ParseRegStringValues(string regOutput)
	{
		string[] array = regOutput.Split('\n');
		for (int i = 0; i < array.Length; i++)
		{
			string[] tokens = array[i].Split(' ', StringSplitOptions.RemoveEmptyEntries);
			int typeIndex = Array.FindIndex(tokens, (string t) => t.Equals("REG_SZ", StringComparison.OrdinalIgnoreCase) || t.Equals("REG_EXPAND_SZ", StringComparison.OrdinalIgnoreCase));
			if (typeIndex >= 1 && typeIndex < tokens.Length - 1)
			{
				yield return string.Join(' ', tokens[(typeIndex + 1)..]);
			}
		}
	}

	private static bool LooksLikeJavaHome(string value)
	{
		string path = Environment.ExpandEnvironmentVariables(value.Trim().Trim('"'));
		if (path.Length == 0 || path.Contains('%'))
		{
			return false;
		}
		if (path.EndsWith("java.exe", StringComparison.OrdinalIgnoreCase))
		{
			return File.Exists(path);
		}
		return JavaExesIn(path).Any();
	}

	public async Task<string> DownloadRuntimeAsync(int majorVersion, IProgress<BatchProgress>? progress, CancellationToken ct = default(CancellationToken))
	{
		TaskCenterService taskCenter = TaskCenterService.Instance;
		AppTask dlTask = taskCenter.Begin($"下载 Java {majorVersion}");
		try
		{
			LauncherPaths.EnsureDataDir();
			string mirror = await TemurinMirror.TryGetUrlAsync(majorVersion, PlatformInfo.AdoptiumOs, PlatformInfo.AdoptiumArch, ct);
			string url;
			if (mirror != null && mirror.Length > 0)
			{
				url = mirror;
				LauncherLog.Write("java", $"Java {majorVersion}：使用国内镜像（Temurin）");
			}
			else
			{
				try
				{
					url = await _downloader.GetAdoptiumDownloadUrlAsync(majorVersion, ct);
				}
				catch (OperationCanceledException)
				{
					throw;
				}
				catch (Exception ex2)
				{
					LauncherLog.Write("java", $"Adoptium 无 Java {majorVersion}（{ex2.Message}），尝试龙井…");
					url = (await GetDragonwellUrlAsync(majorVersion, ct)) ?? throw new InvalidOperationException($"找不到可用的 Java {majorVersion} 运行时（Temurin 与龙井都没有）");
				}
			}
			taskCenter.Update(dlTask, null, "已取得下载地址，开始下载…");
			string archivePath = Path.Combine(LauncherPaths.JavaDir, $"java-{majorVersion}{PlatformInfo.JavaArchiveExtension}");
			await DownloadWithMirrorsAsync(_downloader, url, archivePath, ct);
			taskCenter.Update(dlTask, null, "下载完成，解压安装中…");
			string dest = Path.Combine(LauncherPaths.JavaDir, majorVersion.ToString());
			if (Directory.Exists(dest))
			{
				Directory.Delete(dest, recursive: true);
			}
			Directory.CreateDirectory(dest);
			ExtractRuntimeArchive(archivePath, dest);
			File.Delete(archivePath);
			PromoteJavaHome(dest);
			MakeRuntimeExecutable(dest);
			string result = Path.Combine(dest, "bin", PlatformInfo.JavaExeName);
			taskCenter.Complete(dlTask, "已安装到 " + dest);
			return result;
		}
		catch (OperationCanceledException)
		{
			taskCenter.Fail(dlTask, "已取消");
			throw;
		}
		catch (Exception ex4)
		{
			taskCenter.Fail(dlTask, ex4.Message);
			throw new InvalidOperationException($"自动下载 Java {majorVersion} 失败：{ex4.Message}。" + "启动器会先试 Temurin（Adoptium），失败后兜底龙井（安装包在 GitHub Releases）；连不上 GitHub 时请检查代理/加速器是否正常，或在设置里手动指定已安装的 Java。", ex4);
		}
	}

	internal static async Task DownloadWithMirrorsAsync(DownloadService downloader, string url, string dest, CancellationToken ct)
	{
		List<string> candidates = new List<string>();
		if (url.Contains("github.com/", StringComparison.OrdinalIgnoreCase) || url.Contains("githubusercontent.com/", StringComparison.OrdinalIgnoreCase))
		{
			candidates.Add("https://ghfast.top/" + url);
			candidates.Add("https://gh-proxy.com/" + url);
		}
		candidates.Add(url);
		Exception last = null;
		foreach (string candidate in candidates)
		{
			try
			{
				await downloader.DownloadFileAsync(candidate, dest, null, 3, ct);
				if (candidate != url)
				{
					LauncherLog.Write("java", "GitHub 直连失败/未试，已通过镜像下载：" + candidate);
				}
				return;
			}
			catch (OperationCanceledException)
			{
				throw;
			}
			catch (Exception ex2)
			{
				last = ex2;
				LauncherLog.Write("java", "下载候选失败（换下一个）：" + candidate + " → " + ex2.Message);
			}
		}
		throw last ?? new InvalidOperationException("没有可用的下载地址");
	}

	private static async Task<string?> GetDragonwellUrlAsync(int major, CancellationToken ct)
	{
		_ = 1;
		try
		{
			using HttpClient http = new HttpClient
			{
				Timeout = TimeSpan.FromSeconds(20.0)
			};
			http.DefaultRequestHeaders.UserAgent.ParseAdd("Mozilla/5.0 (Starcloud Launcher)");
			using HttpResponseMessage resp = await http.GetAsync($"https://api.github.com/repos/alibaba/dragonwell{major}/releases/latest", ct);
			if (!resp.IsSuccessStatusCode)
			{
				return null;
			}
			using JsonDocument doc = JsonDocument.Parse(await resp.Content.ReadAsStringAsync(ct));
			return JavaDistributionsService.PickAsset(doc.RootElement, ct);
		}
		catch
		{
			return null;
		}
	}

	internal static void PromoteJavaHome(string dest)
	{
		if (File.Exists(Path.Combine(dest, "bin", PlatformInfo.JavaExeName)))
		{
			return;
		}
		string home = FindJavaHomeDir(dest) ?? throw new InvalidOperationException("Java 解压后未找到 bin/" + PlatformInfo.JavaExeName);
		if (string.Equals(home, dest))
		{
			return;
		}
		string staging = dest + ".promote";
		Directory.CreateDirectory(staging);
		string[] fileSystemEntries = Directory.GetFileSystemEntries(home);
		foreach (string inner in fileSystemEntries)
		{
			string target = Path.Combine(staging, Path.GetFileName(inner));
			if (Directory.Exists(inner))
			{
				Directory.Move(inner, target);
			}
			else
			{
				File.Move(inner, target);
			}
		}
		Directory.Delete(dest, recursive: true);
		Directory.Move(staging, dest);
	}

	private static string? FindJavaHomeDir(string root, int depth = 0)
	{
		if (File.Exists(Path.Combine(root, "bin", PlatformInfo.JavaExeName)))
		{
			return root;
		}
		if (depth >= 3)
		{
			return null;
		}
		string[] array = SafeEnumerateDirectories(root);
		for (int i = 0; i < array.Length; i++)
		{
			string found = FindJavaHomeDir(array[i], depth + 1);
			if (found != null)
			{
				return found;
			}
		}
		return null;
	}

	internal static void ExtractRuntimeArchive(string archivePath, string dest)
	{
		if (OperatingSystem.IsWindows())
		{
			ZipFile.ExtractToDirectory(archivePath, dest, overwriteFiles: true);
			return;
		}
		using FileStream fs = File.OpenRead(archivePath);
		using GZipStream gz = new GZipStream(fs, CompressionMode.Decompress);
		TarFile.ExtractToDirectory(gz, dest, overwriteFiles: true);
	}

	internal static void MakeRuntimeExecutable(string runtimeDir)
	{
		if (!OperatingSystem.IsLinux() && !OperatingSystem.IsMacOS())
		{
			return;
		}
		try
		{
			string[] files = Directory.GetFiles(Path.Combine(runtimeDir, "bin"));
			for (int i = 0; i < files.Length; i++)
			{
				File.SetUnixFileMode(files[i], UnixFileMode.OtherExecute | UnixFileMode.OtherRead | UnixFileMode.GroupExecute | UnixFileMode.GroupRead | UnixFileMode.UserExecute | UnixFileMode.UserWrite | UnixFileMode.UserRead);
			}
			string jspawn = Path.Combine(runtimeDir, "lib", "jspawnserver");
			if (File.Exists(jspawn))
			{
				File.SetUnixFileMode(jspawn, UnixFileMode.OtherExecute | UnixFileMode.OtherRead | UnixFileMode.GroupExecute | UnixFileMode.GroupRead | UnixFileMode.UserExecute | UnixFileMode.UserWrite | UnixFileMode.UserRead);
			}
		}
		catch
		{
		}
	}

	public static void RemoveRuntime(int majorVersion)
	{
		string dir = Path.Combine(LauncherPaths.JavaDir, majorVersion.ToString());
		if (Directory.Exists(dir))
		{
			Directory.Delete(dir, recursive: true);
		}
	}

	public static async Task<JavaRuntime?> ProbeAsync(string exe, CancellationToken ct = default(CancellationToken))
	{
		string version = await GetJavaVersionStringAsync(exe, ct);
		if (version == null)
		{
			return null;
		}
		int major = ParseMajorVersion(version);
		return (major <= 0) ? null : new JavaRuntime(exe, major, version, Is64Bit: true, "custom");
	}

	private static async Task<string?> GetJavaVersionStringAsync(string exe, CancellationToken ct)
	{
		_ = 1;
		try
		{
			ProcessStartInfo psi = new ProcessStartInfo
			{
				FileName = exe,
				Arguments = "-version",
				UseShellExecute = false,
				RedirectStandardError = true,
				RedirectStandardOutput = true,
				CreateNoWindow = true
			};
			using Process p = Process.Start(psi);
			string err = await p.StandardError.ReadToEndAsync(ct);
			await p.WaitForExitAsync(ct);
			return err.Split('\n').FirstOrDefault()?.Trim();
		}
		catch
		{
			return null;
		}
	}

	private static int ParseMajorVersion(string versionLine)
	{
		Match m = Regex.Match(versionLine, "version \"(?<v>[^\"]+)\"");
		if (!m.Success)
		{
			return 0;
		}
		string v = m.Groups["v"].Value;
		if (v.StartsWith("1."))
		{
			if (!int.TryParse(v.AsSpan(2, 1), out var legacy))
			{
				return 0;
			}
			return legacy;
		}
		if (!int.TryParse(v.Split('.')[0], out var major))
		{
			return 0;
		}
		return major;
	}
}
```

观察到的现象和结论：<--- （化学实验后遗症写法）

 - 官网没提供MacOS下载但是Windows版程序（dll内）的代码却有MacOS相关的逻辑。

 - 会把人造人工作室的喷气机大脑运行时Java都当作可以给游戏用的Java。

 - Java版本获取逻辑非常猎奇，不像HMCL一样读Java的`release`文件获取版本信息，它直接他妈的`java.exe --version`再解析stdout获得版本号。

由最后一条结论我们可以大胆猜测：
 - 我们能否创建一个假Java再开始恶搞呢？
 - 如果此时笔者是拥有高达244个java安装的
   [cubk](https://cubk.cn/articles/evaluate-axolotl-launcher/#~:~:text=%E9%82%A3%E4%B9%88%E7%AC%94%E8%80%85%E7%9A%84%E8%AE%A1%E7%AE%97%E6%9C%BA%E6%9C%89%E5%A4%9A%E5%B0%91%E4%B8%AAJava%E5%AE%89%E8%A3%85%E5%91%A2%EF%BC%9F%E8%AE%A9%E7%AC%94%E8%80%85%E6%89%93%E5%BC%80everything%E6%90%9C%E7%B4%A2%E4%B8%80%E4%B8%8B%E3%80%82)
   ，笔者一定会怀疑此款启动器在拿笔者电脑[赚钱](https://xmrig.com/)\(如果成功检测很多java的情况下\)。

那么我们能否创造一个假的JDK环境来骗StarCloud Launcher执行--version再troll呢？

<img src="/assets/media/troll-java-exec.png" alt="Alt Text" title="It ran my fake java to obtain its version information!"/>

此中有真意，欲辨已忘言。


----

补充槽点：

这个启动器的字体貌似还他妈的有问题，疑似(没深挖代码，因为我吃AI slop吃饱了)随机fallback native font或者没调成中文Unicode字型调成日文字型了。

还有他们还他妈的搞了个Polaris大模型（实参数量高达7 billion），自称架构全自研且**不支持英文**，此时我为祖国感到自豪，我们终于掌握了科技话语权。(目前开发计划：4096 起步)

[嘉祥 钟 教你如何正确获得Java版本号](https://github.com/HMCL-dev/HMCL/blob/7e5c51fa8d27de47cc0f34765a245c1a974e2880/HMCLCore/src/main/java/org/jackhuang/hmcl/java/JavaInfo.java#L82)
