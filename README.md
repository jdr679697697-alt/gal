import pygame
import random
import math

pygame.init()
W, H = 1000, 700
screen = pygame.display.set_mode((W, H))
pygame.display.set_caption("Escape Prototype")
clock = pygame.time.Clock()
font = pygame.font.SysFont("arial", 22)

# ==== 地圖（1=牆, 0=地板） ====
TILE = 50
COLS, ROWS = W // TILE, H // TILE
grid = [[0 for _ in range(COLS)] for _ in range(ROWS)]
for x in range(COLS):
    grid[0][x] = grid[ROWS-1][x] = 1
for y in range(ROWS):
    grid[y][0] = grid[y][COLS-1] = 1
for _ in range(40):
    bx, by = random.randint(2, COLS-3), random.randint(2, ROWS-3)
    grid[by][bx] = 1


def walls_rects():
    return [pygame.Rect(x*TILE, y*TILE, TILE, TILE)
            for y in range(ROWS) for x in range(COLS) if grid[y][x] == 1]


WALLS = walls_rects()

# ==== 實體 ====
class Player:
    def __init__(self, x, y):
        self.rect = pygame.Rect(x, y, 26, 26)
        self.speed = 4
        self.hp = 100

    def move(self, dx, dy):
        if dx:
            self.rect.x += dx * self.speed
            for w in WALLS:
                if self.rect.colliderect(w):
                    self.rect.x -= dx * self.speed
                    break
        if dy:
            self.rect.y += dy * self.speed
            for w in WALLS:
                if self.rect.colliderect(w):
                    self.rect.y -= dy * self.speed
                    break

class Killer:
    """殺人犯：直線追擊，碰到玩家扣血"""
    def __init__(self, x, y):
        self.rect = pygame.Rect(x, y, 30, 30)
        self.speed = 1.8

    def update(self, target):
        dx = target.rect.centerx - self.rect.centerx
        dy = target.rect.centery - self.rect.centery
        d = math.hypot(dx, dy) or 1
        self.rect.x += dx / d * self.speed
        self.rect.y += dy / d * self.speed
        for w in WALLS:  # 不穿牆
            if self.rect.colliderect(w):
                self.rect.x -= dx / d * self.speed
                self.rect.y -= dy / d * self.speed
                break

class Ghost:
    """鬼：可穿牆，較慢"""
    def __init__(self, x, y):
        self.rect = pygame.Rect(x, y, 28, 28)
        self.speed = 1.2

    def update(self, target):
        dx = target.rect.centerx - self.rect.centerx
        dy = target.rect.centery - self.rect.centery
        d = math.hypot(dx, dy) or 1
        self.rect.x += dx / d * self.speed   # 穿牆
        self.rect.y += dy / d * self.speed

class Generator:
    def __init__(self, x, y):
        self.rect = pygame.Rect(x, y, 40, 40)
        self.progress = 0

class Exit:
    def __init__(self, x, y):
        self.rect = pygame.Rect(x, y, 60, 60)

# ==== 初始化 ====
player = Player(100, 100)
enemy = random.choice([
    Killer(800, 550),
    Ghost(800, 550),
])
generators = [Generator(random.randint(100, W-150), random.randint(100, H-150)) for _ in range(3)]
exit_gate = Exit(W - 120, H - 120)
gens_done = 0
game_over = False
message = ""

def draw_world():
    screen.fill((30, 30, 35))
    for w in WALLS:
        pygame.draw.rect(screen, (80, 80, 90), w)
    for g in generators:
        color = (0, 200, 0) if g.progress >= 100 else (180, 150, 50)
        pygame.draw.rect(screen, color, g.rect)
        pygame.draw.rect(screen, (255,255,255), g.rect, 2)
    ec = (0, 255, 255) if gens_done >= len(generators) else (100, 100, 100)
    pygame.draw.rect(screen, ec, exit_gate.rect, 3)
    pygame.draw.rect(screen, (200, 50, 50), player.rect)
    ecol = (255, 0, 0) if isinstance(enemy, Killer) else (255, 255, 255)
    pygame.draw.rect(screen, ecol, enemy.rect)

def hud():
    txt = font.render(
        f"HP:{player.hp}  發電機:{gens_done}/{len(generators)}  "
        f"敵:{type(enemy).__name__}", True, (255,255,255))
    screen.blit(txt, (10, 10))
    if message:
        m = font.render(message, True, (255, 255, 0))
        screen.blit(m, (W//2 - m.get_width()//2, H//2))

running = True
while running:
    dt = clock.tick(60)
    for e in pygame.event.get():
        if e.type == pygame.QUIT:
            running = False

    if not game_over:
        keys = pygame.key.get_pressed()
        dx = (keys[pygame.K_d] or keys[pygame.K_RIGHT]) - (keys[pygame.K_a] or keys[pygame.K_LEFT])
        dy = (keys[pygame.K_s] or keys[pygame.K_DOWN]) - (keys[pygame.K_w] or keys[pygame.K_UP])
        player.move(dx, dy)

        # 修發電機（靠近按 E）
        if keys[pygame.K_e]:
            for g in generators:
                if player.rect.colliderect(g.rect) and g.progress < 100:
                    g.progress += 0.8
                    if g.progress >= 100:
                        gens_done += 1

        enemy.update(player)
        if player.rect.colliderect(enemy.rect):
            player.hp -= 1
            # 擊退
            player.rect.x += 3 if player.rect.x < enemy.rect.x else -3

        if player.hp <= 0:
            game_over = True
            message = "被抓住了… 遊戲結束"
        if gens_done >= len(generators) and player.rect.colliderect(exit_gate.rect):
            game_over = True
            message = "成功逃脫！"

    draw_world()
    hud()
    pygame.display.flip()

pygame.quit()# gal
