| cnt | mplier | mplier[0] | mcand     | acc truoc | acc sau   |
|-----|--------|-----------|-----------|-----------|-----------|
| 0   | 1011   | 1         | 0000 1101 | 0000 0000 | 0000 1101 |
| 1   | 0101   | 1         | 0001 1010 | 0000 1101 | 0010 0111 |
| 2   | 0010   | 0         | 0011 0100 | 0010 0111 | 0010 0111 |
| 3   | 0001   | 1         | 0110 1000 | 0010 0111 | 1000 1111 |
Ket qua p =1000 1111 (binary) = 8F (hex) = 143 (decimal)
Vi o cnt = 3, mcand = 0110 1000 (104) can 7 bit, nen 4 bit se lam mat cac bit cao bi dich ra ngoai
cnt chay tu 0 den 3 can 2 bit; voi W = 16 cnt chay tu 0 den 15 nen can 4 bit.
- Canh len nhan yeu cau (req_valid = req_ready = 1): 925ns
- Canh len lam resp_valid len 1: 1085 ns
- So canh clock giua hai thoi diem tren: 16
- Canh len nhan yeu cau ke tiep (phep nhan thu 7): 1105 ns
- acc khi cnt = 0, cnt = 1, cnt = 15: 00000003
- p khi resp_valid = 1: p = 98307
- Khop voi make trace tung chu ky? (co / khong): co
