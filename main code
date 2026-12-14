
import json
import math


def generate_shots(care_areas, side, offset_x, offset_y):
    """
    Generate hexagons from a staggered flat-top hexagonal tiling.

    Each hexagon:
        width  = 2 * side
        height = sqrt(3) * side

    Horizontal spacing between centres = 3 * side
    Vertical spacing between rows = sqrt(3) * side
    Alternate rows are shifted by 1.5 * side.
    """

    dx = 3.0 * side
    dy = math.sqrt(3.0) * side
    half_height = dy / 2.0

    selected = set()
    eps = 1e-10

    for x, y, w, h in care_areas:

        # Find all rows whose hexagon bounding boxes
        # intersect this rectangle.
        j_min = math.ceil(
            (y - half_height - offset_y) / dy - eps
        )

        j_max = math.floor(
            (y + h + half_height - offset_y) / dy + eps
        )

        for j in range(j_min, j_max + 1):

            # Alternate rows are shifted horizontally.
            shift = (j % 2) * 1.5 * side

            base_x = offset_x + shift

            # Find all columns intersecting the rectangle.
            i_min = math.ceil(
                (x - side - base_x) / dx - eps
            )

            i_max = math.floor(
                (x + w + side - base_x) / dx + eps
            )

            for i in range(i_min, i_max + 1):
                selected.add((i, j))

    # Convert lattice indices into actual centres.
    centres = []

    for i, j in selected:
        cx = offset_x + (j % 2) * 1.5 * side + i * dx
        cy = offset_y + j * dy

        centres.append([cx, cy])

    return centres


def find_best_layout(care_areas, side):

    # Search different lattice offsets.
    # Choose the offset producing the fewest shots.
    dx = 3.0 * side
    dy = math.sqrt(3.0) * side

    best_centres = None
    best_count = float("inf")

    divisions = 12

    for ix in range(divisions):
        offset_x = dx * ix / divisions

        for iy in range(divisions):
            offset_y = dy * iy / divisions

            centres = generate_shots(
                care_areas,
                side,
                offset_x,
                offset_y
            )

            count = len(centres)

            if count < best_count:
                best_count = count
                best_centres = centres

    if best_count > 20000:
        raise ValueError("Maximum shot limit exceeded")

    return best_centres


def solve_case(case):

    side = float(case["side"])
    care_areas = case["care_areas"]

    if side <= 0:
        raise ValueError("Hexagon side must be positive")

    if not care_areas:
        return []

    for area in care_areas:
        if len(area) != 4:
            raise ValueError("Invalid care area")

        x, y, w, h = area

        if x < 0 or y < 0 or w <= 0 or h <= 0:
            raise ValueError("Invalid rectangle dimensions")

    return find_best_layout(care_areas, side)


def main():

    with open("Milestone1_input.json", "r") as f:
        data = json.load(f)

    results = []

    for case in data:
        centres = solve_case(case)
        results.append(centres)

    with open("Milestone1_output.json", "w") as f:
        json.dump(results, f, indent=4)

    print(json.dumps(results, indent=4))


if __name__ == "__main__":
    main()
