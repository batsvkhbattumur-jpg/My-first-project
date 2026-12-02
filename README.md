#Game
import math
import pygame

WIDTH, HEIGHT = 900, 600
NUM_VERTEBRAE = 23
SEG = 14             
BONE = 38           


class Leg:
    def __init__(self, side, anchor_idx):
        self.side = side              
        self.anchor_idx = anchor_idx 
        self.foot = None
        self.stepping = False

    def target(self, spine):
        """Хөл буух ёстой цэг: бие талаасаа 60px зайд."""
        a = spine[self.anchor_idx]
        b = spine[self.anchor_idx + 1]
        ang = math.atan2(a.y - b.y, a.x - b.x)  
        side_ang = ang + self.side * math.pi / 2
        t = pygame.Vector2(a.x, a.y)
        t += pygame.Vector2(math.cos(side_ang), math.sin(side_ang)) * 60
        t += pygame.Vector2(math.cos(ang), math.sin(ang)) * 15
        return t

    def update(self, spine):
        t = self.target(spine)
        if self.foot is None:
            self.foot = t
        dist = self.foot.distance_to(t)
        if dist > 50:
            self.stepping = True     
        if self.stepping:
            self.foot = self.foot.lerp(t, 0.3)
            if self.foot.distance_to(t) < 4:
                self.stepping = False

    def draw(self, screen, spine):
        a = spine[self.anchor_idx]
        v = self.foot - a
        d = v.length()
        if d == 0:
            return
        d = min(d, 2 * BONE - 0.01)
        u = v.normalize()
        foot = a + u * d
        h = math.sqrt(BONE ** 2 - (d / 2) ** 2)
        perp = pygame.Vector2(-u.y, u.x) * self.side
        knee = a + u * (d / 2) + perp * h
        pygame.draw.line(screen, (220, 220, 220), a, knee, 3)
        pygame.draw.line(screen, (220, 220, 220), knee, foot, 3)
        pygame.draw.circle(screen, (255, 255, 255), knee, 4)
        pygame.draw.circle(screen, (255, 255, 255), foot, 5)


def main():
    pygame.init()
    screen = pygame.display.set_mode((WIDTH, HEIGHT))
    pygame.display.set_caption("Procedural Skeleton")
    clock = pygame.time.Clock()

    spine = [pygame.Vector2(WIDTH // 2 - i * SEG, HEIGHT // 2)
             for i in range(NUM_VERTEBRAE)]

    legs = [Leg(-1, 4), Leg(1, 4), Leg(-1, 14), Leg(1, 14)]

    running = True
    while running:
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                running = False

        mouse = pygame.Vector2(pygame.mouse.get_pos())
        to_mouse = mouse - spine[0]
        if to_mouse.length() > 5:
            spine[0] += to_mouse.normalize() * min(to_mouse.length(), 4)

        for i in range(1, NUM_VERTEBRAE):
            v = spine[i - 1] - spine[i]
            if v.length() > 0:
                spine[i] = spine[i - 1] - v.normalize() * SEG

        for leg in legs:
            leg.update(spine)

        screen.fill((10, 10, 20))
        for leg in legs:
            leg.draw(screen, spine)

        for i in range(1, NUM_VERTEBRAE - 1):
            a, b = spine[i - 1], spine[i + 1]
            d = b - a
            if d.length() == 0:
                continue
            n = pygame.Vector2(-d.y, d.x).normalize()
            rib = max(4, 26 - i)   # сүүл рүү богиносно
            pygame.draw.line(screen, (150, 150, 160),
                             spine[i] + n * rib, spine[i] - n * rib, 2)

        pygame.draw.lines(screen, (230, 230, 230), False, spine, 3)
        for p in spine:
            pygame.draw.circle(screen, (255, 255, 255), p, 4)
        pygame.draw.circle(screen, (255, 255, 255), spine[0], 10)

        pygame.display.flip()
        clock.tick(60)

    pygame.quit()


main()

