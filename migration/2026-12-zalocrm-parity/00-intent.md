# Intent: dua parity ZaloCRM sang omni-core

## Muc tieu

omni-core thay duoc ZaloCRM cho nghiep vu CRM Zalo. Toan bo 205 route thieu va 75 route stub tro thanh hanh vi that, tra dung contract, chay tren VPS 2.

## Vi sao

- ZaloCRM la ban dang chay that: 325.062 tin nhan, 946 tin trong 7 ngay, 45 nick Zalo.
- omni-core tren VPS 2 co 3 tin nhan, 0 nick connected, 18.151 contact va 4.175 hoi thoai.
- 205 route thieu nam o cac luong khong the cat: Service API cho he thong ngoai, lead-pool, lead-intake, thao tac ban be theo nick.
- 75 route stub tra 410, 501 hoac 200 gia. Mot so route tra 200 gia, nen client tuong da thanh cong.

## Dinh nghia hoan thanh

Bon dieu kien do duoc, dung o mot commit cu the:

1. tools/parity bao 0 missing va 0 stub trong pham vi P0. Phan ngoai pham vi duoc liet ke trong manifest voi ly do.
2. Moi route ported tra dung status va dung shape khi chay tren preview lane VPS 2 voi DB that.
3. Ba luong E2E chay tren omni: nhan lead tu Sheet den chia sale; inbox nhan va gui tin; bao gia den hop dong.
4. CI VPS 2 xanh o head merge, va parity khong giam so voi baseline.

## Khong lam

- Storefront, webchat, WhatsApp ca nhan, Line ca nhan. Day la phan omni da hon ZaloCRM.
- Thiet ke lai giao dien. Chi sua cho go: Contracts, RFM, LeadPool Pipeline, Content, Social Post, TroLy, Setup.
- Port 1-1 ma TypeScript. Chi port hanh vi va contract.
- Khoi phuc day du thu vien media. Chi mo lai upload logo neu operator chon phuong an do.
- Thay doi response cua route dang co.

## Rang buoc

- Khong tra 200 gia hoac 501 cho route trong pham vi. Loi phai co status that (AGENTS.md 3.7).
- Moi query loc theo tenant. Quyen theo route duoc kiem o mot bang trung tam.
- Moi command ghi audit log theo AGENTS.md 3.6.
- Migration co ca up va down. Khong xoa du lieu.
- CI chay tren VPS 2. Khong tin ket qua tren may Mac.

## Thay doi nho nhat giai quyet duoc yeu cau

Khong port 205 route trong mot lan. Thay doi nho nhat la mot cong parity tu dong va mot lane CI tren VPS 2. Cong nay bien 205 route thanh mot danh sach co the giao viec, va moi PR sau do chung minh duoc no lam giam so route thieu. PR-01 lam viec do.

## Quyet dinh nen

- Manifest route la nguon su that duy nhat. Khong dem route bang tay.
- Dung lai pattern BC hien co: domain, application, infrastructure, interfaces/http, test. Khong tao abstraction moi cho tung endpoint.
- Route table va quyen duoc lam mot lan truoc khi port hang loat. Neu khong, moi handler bi sua hai lan.
- Moi PR la mot don vi kiem chung: unit, live, perf.

## Cau hoi mo

- Media: bo han thu vien, hay dung lai? Anh huong PR-09.
- gateway-zalo co API find, online, recommendations, block khong? Anh huong PR-06.
- Tai khoan GitHub hien tai khong phai admin, nen khong dang ky duoc self-hosted runner. CI VPS 2 se la script bat buoc cho toi khi co runner.
