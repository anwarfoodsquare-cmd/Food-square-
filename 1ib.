import 'package:flutter/material.dart';

void main() => runApp(const App());

class App extends StatelessWidget {
  const App({super.key});
  @override
  Widget build(BuildContext context) => MaterialApp(
        debugShowCheckedModeBanner: false,
        theme: ThemeData(colorSchemeSeed: Colors.red, useMaterial3: true),
        home: const Billing(),
      );
}

const rawMenu = [
  'Burgers|Chicken Patti:250,Cheesy Patti:300,Crunch:280,Zinger:350,Pizza Burger:450,Tower:500,Tikka Burger:300,Mighty:550,Big Patti:400,Hot Spicy:450',
  'Shawarma|Chicken Shawarma:180,Cheesy Shawarma:250,Zinger Shawarma:250,Arabic Shawarma:300,Zinger Cheesy:300,Pizza Shawarma:450',
  'Pratha|Chicken Roll:300,Cheesy Roll:350,Zinger Roll:300,Kababish Roll:300,Malai Boti Roll:300,Tikka Pizza Pratha:550,Fajita Pizza Pratha:550,Kabab Pizza Pratha:600,Crunch Pizza Pratha:600',
  'Fries Broast|Regular Fries:100,Large Fries:200,Family Fries:300,Loaded Fries:600,Drum Stick:180,Leg Piece:300,Hot Wings 6:300,Chest Piece:350,Bake Wings 6:350,Bake Wings 12:650,Nuggets 6:350',
  'Pizza|Tikka S:570,Tikka M:1050,Tikka L:1550,Tikka XL:1950,Fajita S:570,Fajita M:1050,Fajita L:1550,Fajita XL:1950,Behari S:700,Behari M:1150,Behari L:1650,Behari XL:2150,Malai Boti S:700,Cheesy Crust S:700,Crown Crust S:700,Special S:700,Extra Top S:100,Extra Top M:150,Extra Top L:200,Extra Top XL:250,Special Sauce:50',
  'Deals|Deal 1:650,Deal 2:1100,Deal 3:1650,Deal 4:2050,Deal 5:1199,Deal 6:2099,Deal 7:3099,Deal 8:899,Deal 9:899,Deal 10:999,Deal 11:1299,Deal 12:999,Deal 13:1199,Deal 14:1599,Deal 15:1299,Deal 16:1799,Deal 17:2099,Deal 18:2299,Deal 19:1999,Deal 20:2399,Deal 21:2599,Deal 22:3499,Deal 23:3199,Deal 24:2999,Deal 25:3899',
  'Drinks|250ML:60,350ML:80,500ML:120,Tin Pack:120,1LT:160,1.5LT:200,2LT:250',
];

Map<String, Map<String, int>> buildMenu() {
  final result = <String, Map<String, int>>{};
  for (final line in rawMenu) {
    final parts = line.split('|');
    final items = <String, int>{};
    for (final item in parts[1].split(',')) {
      final p = item.split(':');
      items[p[0]] = int.parse(p[1]);
    }
    result[parts[0]] = items;
  }
  return result;
}

class Billing extends StatefulWidget {
  const Billing({super.key});
  @override
  State<Billing> createState() => _BillingState();
}

class _BillingState extends State<Billing> {
  final menu = buildMenu();
  String category = 'Burgers';
  final cart = <String, int>{};
  final prices = <String, int>{};
  String payment = 'Cash';
  final discountCtrl = TextEditingController(text: '0');
  final cashCtrl = TextEditingController(text: '0');
  int billNo = 101;

  int get total =>
      cart.entries.fold(0, (s, e) => s + prices[e.key]! * e.value);
  int get discount => int.tryParse(discountCtrl.text) ?? 0;
  int get grand => total - discount;
  int get cash => int.tryParse(cashCtrl.text) ?? 0;

  String billText() {
    final b = StringBuffer()
      ..writeln('        FOOD SQUARE')
      ..writeln('Nimak Mandi, Kalabagh Road')
      ..writeln('Mari Indus (Mianwali)')
      ..writeln('0335-5399111 / 0305-5399111')
      ..writeln('--------------------------------')
      ..writeln('Bill No: $billNo');
    cart.forEach((n, q) => b.writeln('$n x$q = ${prices[n]! * q}'));
    b
      ..writeln('--------------------------------')
      ..writeln('Total: $total')
      ..writeln('Discount: $discount')
      ..writeln('Grand Total: $grand')
      ..writeln('Payment: $payment');
    if (payment == 'Cash') {
      b.writeln('Cash Diye: $cash');
      b.writeln('Baqaya: ${cash - grand}');
    }
    b.writeln('     Shukriya! Phir Aaiye ga');
    return b.toString();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Food Square Billing')),
      body: Column(children: [
        SingleChildScrollView(
          scrollDirection: Axis.horizontal,
          child: Row(
            children: menu.keys
                .map((c) => Padding(
                      padding: const EdgeInsets.all(4),
                      child: ChoiceChip(
                        label: Text(c),
                        selected: category == c,
                        onSelected: (_) => setState(() => category = c),
                      ),
                    ))
                .toList(),
          ),
        ),
        Expanded(
          child: ListView(
            children: menu[category]!.entries
                .map((item) => ListTile(
                      title: Text(item.key),
                      subtitle: Text('Rs ${item.value}'),
                      trailing: Text('${cart[item.key] ?? 0}',
                          style: const TextStyle(fontSize: 18)),
                      onTap: () => setState(() {
                        prices[item.key] = item.value;
                        cart[item.key] = (cart[item.key] ?? 0) + 1;
                      }),
                      onLongPress: () => setState(() {
                        if ((cart[item.key] ?? 0) > 1) {
                          cart[item.key] = cart[item.key]! - 1;
                        } else {
                          cart.remove(item.key);
                        }
                      }),
                    ))
                .toList(),
          ),
        ),
        Padding(
          padding: const EdgeInsets.all(12),
          child: Column(children: [
            Row(children: [
              Expanded(
                  child: TextField(
                      controller: discountCtrl,
                      keyboardType: TextInputType.number,
                      decoration:
                          const InputDecoration(labelText: 'Discount'),
                      onChanged: (_) => setState(() {}))),
              const SizedBox(width: 8),
              Expanded(
                  child: TextField(
                      controller: cashCtrl,
                      keyboardType: TextInputType.number,
                      decoration:
                          const InputDecoration(labelText: 'Cash Diye'),
                      onChanged: (_) => setState(() {}))),
            ]),
            Row(children: [
              Radio<String>(
                  value: 'Cash',
                  groupValue: payment,
                  onChanged: (v) => setState(() => payment = v!)),
              const Text('Cash'),
              Radio<String>(
                  value: 'Online',
                  groupValue: payment,
                  onChanged: (v) => setState(() => payment = v!)),
              const Text('Online'),
            ]),
            Text('Total: $total  Grand: $grand  Baqaya: ${cash - grand}',
                style: const TextStyle(
                    fontSize: 16, fontWeight: FontWeight.bold)),
            const SizedBox(height: 8),
            Row(children: [
              Expanded(
                  child: OutlinedButton(
                      onPressed: () =>
                          setState(() { cart.clear(); billNo++; }),
                      child: const Text('New Bill'))),
              const SizedBox(width: 8),
              Expanded(
                  child: ElevatedButton(
                      onPressed: cart.isEmpty
                          ? null
                          : () => showDialog(
                                context: context,
                                builder: (_) => AlertDialog(
                                  title: const Text('Bill - 58mm'),
                                  content: SingleChildScrollView(
                                      child: Text(billText(),
                                          style: const TextStyle(
                                              fontFamily: 'monospace'))),
                                  actions: [
                                    TextButton(
                                        onPressed: () =>
                                            Navigator.pop(context),
                                        child: const Text('Band Karo'))
                                  ],
                                ),
                              ),
                      child: const Text('Bill Dekho'))),
            ]),
          ]),
        ),
      ]),
    );
  }
}
