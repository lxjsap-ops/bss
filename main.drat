import 'package:flutter/material.dart';

void main() => runApp(BSSApp());

class BSSApp extends StatefulWidget {
  @override
  _BSSAppState createState() => _BSSAppState();
}

class _BSSAppState extends State<BSSApp> {
  bool isDark = true;
  int index = 0;
  String danaNumber = "ISI_NOMOR_DANA_LU_DARI_BOT"; // ganti pake nomor di bot lu
  String channelUrl = "https://whatsapp.com/channel/0029Vb8oy0A4Y9lmYYGSqG3Q";
  String tiktok = "@x_aja_";

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      theme: isDark ? ThemeData.dark().copyWith(scaffoldBackgroundColor: Colors.black) : ThemeData.light(),
      home: Scaffold(
        appBar: AppBar(
          title: Text("BSS", style: TextStyle(fontWeight: FontWeight.bold)),
          actions: [
            IconButton(
              icon: Icon(isDark ? Icons.light_mode : Icons.dark_mode),
              onPressed: () => setState(() => isDark = !isDark),
            )
          ],
        ),
        body: index == 0 ? buildFitur() : index == 1 ? buildPack() : buildProfil(),
        bottomNavigationBar: BottomNavigationBar(
          currentIndex: index,
          onTap: (i) => setState(() => index = i),
          items: [
            BottomNavigationBarItem(icon: Icon(Icons.grid_view), label: "Fitur"),
            BottomNavigationBarItem(icon: Icon(Icons.folder), label: "Pack"),
            BottomNavigationBarItem(icon: Icon(Icons.person), label: "Profil"),
          ],
        ),
      ),
    );
  }

  Widget buildFitur() {
    List<String> fitur = [
      "Video Stiker",
      "Stiker + Suara",
      "Foto + Stiker",
      "Foto + Stiker + Suara",
      "STIKER TEKS",
      "Stiker Jadi dari Orang Lain",
    ];
    return ListView(
      padding: EdgeInsets.all(16),
      children: [
        Container(
          padding: EdgeInsets.all(16),
          decoration: BoxDecoration(color: isDark ? Colors.grey[900] : Colors.grey[200], borderRadius: BorderRadius.circular(16)),
          child: Column(crossAxisAlignment: CrossAxisAlignment.start, children: [
            Text("Wajib Gabung Saluran Dulu", style: TextStyle(fontWeight: FontWeight.bold, fontSize: 16)),
            SizedBox(height: 8),
            ElevatedButton(onPressed: () {}, child: Text("GABUNG SALURAN")),
          ]),
        ),
        SizedBox(height: 16),
        ...fitur.map((f) => Card(
          child: ListTile(title: Text(f, style: TextStyle(fontWeight: f == "STIKER TEKS" ? FontWeight.bold : FontWeight.normal)), trailing: Icon(Icons.arrow_forward_ios, size: 14), onTap: () {}),
        )).toList(),
      ],
    );
  }

  Widget buildPack() {
    return Center(child: Text("Pack Stiker Kamu\nSimpan ke Pack / Post ke Saluran"));
  }

  Widget buildProfil() {
    return ListView(padding: EdgeInsets.all(16), children: [
      ListTile(title: Text("TikTok"), subtitle: Text(tiktok)),
      ListTile(title: Text("DANA Donasi"), subtitle: Text(danaNumber), trailing: Icon(Icons.copy)),
      SizedBox(height: 16),
      Text("Peringkat Donatur", style: TextStyle(fontWeight: FontWeight.bold)),
      ListTile(title: Text("@lila - 500.000"), subtitle: Text("Emas")),
      ListTile(title: Text("@madog - 450.000"), subtitle: Text("Perak")),
      ListTile(title: Text("@laili - 300.000"), subtitle: Text("Perunggu")),
      ListTile(title: Text("@supri - 10.000")),
      ListTile(title: Text("@zaid - 1.000")),
    ]);
  }
}
