import 'package:flutter/material.dart';
import 'package:better_player/better_player.dart';

void main() {
  WidgetsFlutterBinding.ensureInitialized();
  runApp(const BestTvAppInWorld());
}

class BestTvAppInWorld extends StatelessWidget {
  const BestTvAppInWorld({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      title: 'ULTRA TV PRO',
      // تصميم عصري ومظلم بألوان نيون (Netflix & Spotify Dynamic Style)
      theme: ThemeData(
        brightness: Brightness.dark,
        scaffoldBackgroundColor: const Color(0xFF020617), // أسود ملكي غامق مريح جداً للعين
        colorScheme: const ColorScheme.dark(
          primary: Color(0xFF3B82F6), // الأزرق النيون للتحكم
          secondary: Color(0xFF10B981), // الأخضر للمباريات المباشرة
          surface: Color(0xFF0F172A), // رمادي غامق للبطاقات
        ),
        useMaterial3: true,
      ),
      home: const ActivationCodeScreen(), // يبدأ التطبيق بطلب كود التفعيل
    );
  }
}

// ==========================================
// 1. صفحة كود التفعيل السري عند فتح التطبيق
// ==========================================
class ActivationCodeScreen extends StatefulWidget {
  const ActivationCodeScreen({super.key});

  @override
  State<ActivationCodeScreen> createState() => _ActivationCodeScreenState();
}

class _ActivationCodeScreenState extends State<ActivationCodeScreen> {
  final TextEditingController _codeController = TextEditingController();
  final String _correctCode = "2026"; // 🔴 هذا هو الكود السري للدخول، تقدر تبدلو هنا
  bool _isLoading = false;

  void _checkCode() async {
    setState(() => _isLoading = true);
    // محاكاة سريعة لحماية وثبات الكود
    await Future.delayed(const Duration(milliseconds: 800));
    setState(() => _isLoading = false);

    if (_codeController.text == _correctCode) {
      if (!mounted) return;
      Navigator.pushReplacement(
        context,
        MaterialPageRoute(builder: (_) => const MainAppDashboard()),
      );
    } else {
      if (!mounted) return;
      ScaffoldMessenger.of(context).showSnackBar(
        const SnackBar(
          content: Text('❌ الكود غير صحيح! يرجى إدخال الكود الصحيح لفتح البث.', textAlign: TextAlign.right),
          backgroundColor: Colors.redAccent,
        ),
      );
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Center(
        child: SingleChildScrollView(
          padding: const EdgeInsets.all(28.0),
          child: Column(
            mainAxisAlignment: MainAxisAlignment.center,
            children: [
              // أيقونة مضيئة عصرية
              Container(
                padding: const EdgeInsets.all(24),
                decoration: BoxDecoration(
                  shape: BoxShape.circle,
                  color: Theme.of(context).colorScheme.primary.withOpacity(0.1),
                ),
                child: Icon(Icons.bolt_rounded, size: 70, color: Theme.of(context).colorScheme.primary),
              ),
              const SizedBox(height: 24),
              const Text('ULTRA STREAM PRO', style: TextStyle(fontSize: 28, fontWeight: FontWeight.black, letterSpacing: 1.5)),
              const SizedBox(height: 8),
              const Text('أدخل كود التفعيل المجاني لفتح القنوات والأفلام بجودة HD', textAlign: TextAlign.center, style: TextStyle(fontSize: 14, color: Colors.grey)),
              const SizedBox(height: 40),
              // خانة الكود بتصميم نقي
              TextField(
                controller: _codeController,
                keyboardType: TextInputType.number,
                obscureText: true,
                textAlign: TextAlign.center,
                style: const TextStyle(fontSize: 26, letterSpacing: 12, fontWeight: FontWeight.bold),
                decoration: InputDecoration(
                  hintText: "••••",
                  hintStyle: const TextStyle(letterSpacing: 0, color: Colors.white24),
                  filled: true,
                  fillColor: Theme.of(context).colorScheme.surface,
                  border: OutlineInputBorder(borderRadius: BorderRadius.circular(20), borderSide: BorderSide.none),
                  focusedBorder: OutlineInputBorder(
                    borderRadius: BorderRadius.circular(20),
                    borderSide: BorderSide(color: Theme.of(context).colorScheme.primary, width: 2),
                  ),
                ),
              ),
              const SizedBox(height: 24),
              // زر الدخول الاحترافي
              SizedBox(
                width: double.infinity,
                height: 58,
                child: ElevatedButton(
                  onPressed: _isLoading ? null : _checkCode,
                  style: ElevatedButton.styleFrom(
                    backgroundColor: Theme.of(context).colorScheme.primary,
                    shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(20)),
                    elevation: 5,
                  ),
                  child: _isLoading 
                    ? const CircularProgressIndicator(color: Colors.white)
                    : const Text('دخول إلى التطبيق 🚀', style: TextStyle(fontSize: 16, fontWeight: FontWeight.bold, color: Colors.white)),
                ),
              ),
            ],
          ),
        ),
      ),
    );
  }
}

// ==========================================
// 2. لوحة التحكم الرئيسية (التنقل السفلي)
// ==========================================
class MainAppDashboard extends StatefulWidget {
  const MainAppDashboard({super.key});

  @override
  State<MainAppDashboard> createState() => _MainAppDashboardState();
}

class _MainAppDashboardState extends State<MainAppDashboard> {
  int _currentTab = 0;

  final List<Widget> _screens = [
    const MatchesTabScreen(),
    const ChannelsTabScreen(),
    const MoviesTabScreen(),
  ];

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('ULTRA TV', style: TextStyle(fontWeight: FontWeight.black, fontSize: 22, letterSpacing: 1)),
        backgroundColor: const Color(0xFF020617),
        elevation: 0,
        centerTitle: false,
      ),
      body: Column(
        children: [
          Expanded(child: _screens[_currentTab]),
          // مكان جاهز وفارغ للإعلانات لتحقيق أرباح تلقائية
          Container(
            width: double.infinity,
            height: 55,
            color: const Color(0xFF0F172A),
            child: const Center(child: Text('💰 مساحة إعلانات Google AdMob (تحقيق أرباح)', style: TextStyle(color: Colors.white30, fontSize: 11))),
          )
        ],
      ),
      bottomNavigationBar: NavigationBar(
        selectedIndex: _currentTab,
        onDestinationSelected: (index) => setState(() => _currentTab = index),
        backgroundColor: const Color(0xFF0F172A),
        indicatorColor: Theme.of(context).colorScheme.primary.withOpacity(0.15),
        destinations: const [
          NavigationDestination(icon: Icon(Icons.sports_soccer_rounded), label: 'المباريات'),
          NavigationDestination(icon: Icon(Icons.live_tv_rounded), label: 'القنوات'),
          NavigationDestination(icon: Icon(Icons.movie_creation_rounded), label: 'الأفلام'),
        ],
      ),
    );
  }
}

// ==========================================
// 3. صفحة المباريات المباشرة
// ==========================================
class MatchesTabScreen extends StatelessWidget {
  const MatchesTabScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return ListView(
      padding: const EdgeInsets.all(16),
      children: [
        const Row(
          children: [
            CircleAvatar(radius: 5, backgroundColor: Colors.red),
            SizedBox(width: 8),
            Text('مباريات جارية الآن مباشر ⚡', style: TextStyle(fontSize: 16, fontWeight: FontWeight.bold)),
          ],
        ),
        const SizedBox(height: 16),
        // 🔴 هنا كلي عليك تبدل الروابط الحقيقية (m3u8) ديال البث
        _buildMatchCard(context, "مانشستر سيتي", "ليفربول", "beIN Sports HD 1", "https://sample.vodobox.net/skate_phantom_flex_4k/skate_phantom_flex_4k.m3u8"),
        _buildMatchCard(context, "الوداد البيضاوي", "الرجاء البيضاوي", "Arryadia TNT", "https://bitdash-a.akamaihd.net/content/MI201109210084_1/m3u8s/f08e80da-bf1d-4e3d-8899-f0f6155f6efa.m3u8"),
      ],
    );
  }

  Widget _buildMatchCard(BuildContext context, String team1, String team2, String channel, String streamUrl) {
    return Card(
      color: Theme.of(context).colorScheme.surface,
      shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(24), side: const BorderSide(color: Colors.white05)),
      margin: const EdgeInsets.only(bottom: 16),
      child: Padding(
        padding: const EdgeInsets.all(20.0),
        child: Column(
          children: [
            Row(
              mainAxisAlignment: MainAxisAlignment.spaceBetween,
              children: [
                Expanded(child: Text(team1, textAlign: TextAlign.center, style: const TextStyle(fontWeight: FontWeight.bold))),
                Container(
                  padding: const EdgeInsets.symmetric(horizontal: 12, vertical: 4),
                  decoration: BoxDecoration(color: Colors.red.withOpacity(0.15), borderRadius: BorderRadius.circular(20)),
                  child: const Text('LIVE HD', style: TextStyle(color: Colors.red, fontWeight: FontWeight.bold, fontSize: 11)),
                ),
                Expanded(child: Text(team2, textAlign: TextAlign.center, style: const TextStyle(fontWeight: FontWeight.bold))),
              ],
            ),
            const Divider(height: 24, color: Colors.white10),
            Row(
              mainAxisAlignment: MainAxisAlignment.spaceBetween,
              children: [
                Text('📺 $channel', style: const TextStyle(color: Colors.white38, fontSize: 13)),
                ElevatedButton(
                  onPressed: () {
                    Navigator.push(context, MaterialPageRoute(builder: (_) => CustomVideoPlayerPage(streamUrl: streamUrl, title: "$team1 VS $team2")));
                  },
                  style: ElevatedButton.styleFrom(backgroundColor: Theme.of(context).colorScheme.primary, foregroundColor: Colors.white, shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(14))),
                  child: const Text('شاهد الآن'),
                )
              ],
            )
          ],
        ),
      ),
    );
  }
}

// ==========================================
// 4. صفحة القنوات العالمية
// ==========================================
class ChannelsTabScreen extends StatelessWidget {
  const ChannelsTabScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return GridView.count(
      crossAxisCount: 2,
      padding: const EdgeInsets.all(16),
      crossAxisSpacing: 16,
      mainAxisSpacing: 16,
      children: [
        // 🔴 حط هنا روابط القنوات التلفزية لي بغيتي
        _buildChannelItem(context, "BeIN Sports 1", Icons.sports_soccer, "رابط_قناة_بين_هنا"),
        _buildChannelItem(context, "MBC 1", Icons.tv, "رابط_قناة_ام_بي_سي"),
        _buildChannelItem(context, "Sky News", Icons.newspaper, "رابط_قناة_سكاي"),
        _buildChannelItem(context, "National Geographic", Icons.nature, "رابط_ناشيونال_جيوغرافيك"),
      ],
    );
  }

  Widget _buildChannelItem(BuildContext context, String name, IconData icon, String url) {
    return InkWell(
      onTap: () {
        Navigator.push(context, MaterialPageRoute(builder: (_) => CustomVideoPlayerPage(streamUrl: url, title: name)));
      },
      borderRadius: BorderRadius.circular(20),
      child: Container(
        decoration: BoxDecoration(color: Theme.of(context).colorScheme.surface, borderRadius: BorderRadius.circular(20), border: Border.all(color: Colors.white05)),
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Icon(icon, size: 40, color: Theme.of(context).colorScheme.primary),
            const SizedBox(height: 12),
            Text(name, style: const TextStyle(fontWeight: FontWeight.bold, fontSize: 14)),
          ],
        ),
      ),
    );
  }
}

// ==========================================
// 5. صفحة الأفلام والمسلسلات
// ==========================================
class MoviesTabScreen extends StatelessWidget {
  const MoviesTabScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return ListView(
      padding: const EdgeInsets.all(16),
      children: [
        const Text('أحدث الأفلام المضافة 🎬', style: TextStyle(fontSize: 16, fontWeight: FontWeight.bold)),
        const SizedBox(height: 16),
        // 🔴 حط هنا روابط ملفات الفيديو ديال الأفلام (mp4 أو m3u8)
        _buildMovieRow(context, "فيلم الأكشن والإثارة 2026", "ساعتين - HD", "رابط_الفيلم_هنا"),
        _buildMovieRow(context, "فيلم الخيال العلمي الحائز على جوائز", "ساعة ونصف - 4K", "رابط_الفيلم_هنا"),
      ],
    );
  }

  Widget _buildMovieRow(BuildContext context, String title, String info, String url) {
    return Card(
      color: Theme.of(context).colorScheme.surface,
      margin: const EdgeInsets.only(bottom: 12),
      shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(16)),
      child: ListTile(
        leading: Icon(Icons.movie_rounded, color: Theme.of(context).colorScheme.secondary),
        title: Text(title, style: const TextStyle(fontWeight: FontWeight.bold, fontSize: 14)),
        subtitle: Text(info, style: const TextStyle(color: Colors.grey, fontSize: 12)),
        trailing: const Icon(Icons.play_circle_fill_rounded, size: 32, color: Colors.white),
        onTap: () {
          Navigator.push(context, MaterialPageRoute(builder: (_) => CustomVideoPlayerPage(streamUrl: url, title: title)));
        },
      ),
    );
  }
}

// ==========================================
// 6. شاشة مشغل الفيديو الإحترافي (ضد التقطيع والتوقف تلقائياً)
// ==========================================
class CustomVideoPlayerPage extends StatefulWidget {
  final String streamUrl;
  final String title;
  const CustomVideoPlayerPage({super.key, required this.streamUrl, required this.title});

  @override
  State<CustomVideoPlayerPage> createState() => _CustomVideoPlayerPageState();
}

class _CustomVideoPlayerPageState extends State<CustomVideoPlayerPage> {
  late BetterPlayerController _playerController;

  @override
  void initState() {
    super.initState();
    BetterPlayerConfiguration config = const BetterPlayerConfiguration(
      aspectRatio: 16 / 9,
      autoPlay: true,
      fit: BoxFit.contain,
      allowedScreenRotations: [ScreenRotation.horizontalLeft, ScreenRotation.horizontalRight], // التدوير التلقائي للشاشة
      controlsConfiguration: BetterPlayerControlsConfiguration(
        enableFullscreen: true,
        enableMute: true,
        loadingWidget: CircularProgressIndicator(color: Colors.blue), // أنيميشن التحميل العصري
      ),
    );
    _playerController = BetterPlayerController(config);
    _playerController.setupDataSource(BetterPlayerDataSource(
      BetterPlayerDataSourceType.network, 
      widget.streamUrl,
      liveStream: true, // تفعيل التخزين المؤقت الذكي لمنع التقطيع ف البث المباشر
    ));
  }

  @override
  void dispose() {
    _playerController.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(widget.title), backgroundColor: const Color(0xFF020617)),
      body: Column(
        children: [
          BetterPlayer(controller: _playerController),
          const Padding(
            padding: EdgeInsets.all(20.0),
            child: Text(
              'ℹ️ المشغل مزود بخاصية التعديل التلقائي للجودة حسب سرعة الأنترنت لديك لضمان عدم التقطيع.', 
              textAlign: TextAlign.center, 
              style: TextStyle(color: Colors.white38, fontSize: 13),
            ),
          ),
        ],
      ),
    );
  }
}
