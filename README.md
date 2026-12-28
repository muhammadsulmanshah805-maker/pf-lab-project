# pf-lab-project
// Updates the book record after it has been selected 3
void guiUpdate()
{
    int i = findBook(selectedID);
    int newID;
    if (i < 0) return;
    if (!parseID(newIdBox.text, newID)) { showMessage("Book ID must be a positive number.", false); return; }
    if (newID != selectedID && idExists(newID)) { showMessage("This Book ID already exists!", false); return; }
    if (titleBox.text.empty() || authorBox.text.empty()) { showMessage("Title and author cannot be empty!", false); return; }
    books[i].id = newID;
    books[i].title = titleBox.text;
    books[i].author = authorBox.text;
    selectedID = 0;
    idBox.text = "";
    activeBox = &idBox;
    saveAndReport("Book record updated successfully!");
}
void guiDelete()
{
    int i = findBook(selectedID);
    if (i < 0 || !books[i].available) return;
    for (int j = i; j < totalBooks - 1; j++)
        books[j] = books[j + 1];
    totalBooks--;
    selectedID = 0;
    idBox.text = "";
    activeBox = &idBox;
    saveAndReport("Book deleted successfully!");
}
// ---------------------------- Drawing --------------------------------
// Draws the list of books. Clicking a row copies its ID into the form.
void drawTable(const vector<int> &rows, float top)
{
    const float x = 260, w = 810, rowH = 32;
    DrawRectangle((int)x, (int)top, (int)w, (int)rowH, NAVY_BG);
    drawText("Book ID", x + 12, top + 7, 18, WHITE);
    drawText("Title", x + 120, top + 7, 18, WHITE);
    drawText("Author", x + 450, top + 7, 18, WHITE);
    drawText("Status", x + 690, top + 7, 18, WHITE);
    int visible = (int)((SCREEN_H - 90 - (top + rowH)) / rowH);
    int maxScroll = (int)rows.size() - visible;
    if (maxScroll < 0) maxScroll = 0;
    scrollRow -= (int)GetMouseWheelMove();
    if (scrollRow > maxScroll) scrollRow = maxScroll;
    if (scrollRow < 0) scrollRow = 0;
    for (int r = 0; r < visible && r + scrollRow < (int)rows.size(); r++)
    {
        const Book &b = books[rows[r + scrollRow]];
        Rectangle line = { x, top + rowH * (r + 1), w, rowH };
        bool hover = CheckCollisionPointRec(GetMousePosition(), line);
        DrawRectangleRec(line, hover ? Color{ 219, 234, 254, 255 } : WHITE);
        DrawLine((int)x, (int)(line.y + rowH), (int)(x + w), (int)(line.y + rowH), BORDER);
        drawText(to_string(b.id), x + 12, line.y + 7, 18, TEXT_C);
        drawText(fitText(b.title, 18, 315), x + 120, line.y + 7, 18, TEXT_C);
        drawText(fitText(b.author, 18, 225), x + 450, line.y + 7, 18, TEXT_C);
        drawText(b.available ? "Available" : "Issued", x + 690, line.y + 7, 18, b.available ? GOOD : BAD);
        if (hover && IsMouseButtonPressed(MOUSE_BUTTON_LEFT) &&
            (screen == ISSUE || screen == RETURN_BOOK || screen == UPDATE || screen == REMOVE))
        {
            idBox.text = to_string(b.id);
            if (screen == UPDATE || screen == REMOVE) guiSelect();
        }
    }
    if (rows.empty())
        drawText("No books to show.", x + 12, top + rowH + 12, 18, TEXT_C);
}
void drawScreen(bool &quit)
{
    const char *names[] = { "Add New Book", "View All Books", "Search Book", "Issue Book",
                            "Return Book", "Update Record", "Delete Record" };
    // Side menu
    DrawRectangle(0, 0, 230, SCREEN_H, NAVY_BG);
    drawText("LIBRARY", 24, 24, 32, WHITE);
    drawText("Management System", 24, 58, 18, BORDER);
    Screen next = screen;
    for (int i = 0; i < 7; i++)
    {
        Color c = (screen == i) ? ACCENT : Color{ 45, 65, 98, 255 };
        if (button({ 16, 110.0f + i * 54, 198, 44 }, names[i], c)) next = (Screen)i;
    }
    if (button({ 16, 630, 198, 44 }, "Exit", BAD)) quit = true;

    if (next != screen) { changeScreen(next); return; }
    bool enter = IsKeyPressed(KEY_ENTER) || IsKeyPressed(KEY_KP_ENTER);
    drawText(names[screen], 260, 24, 30, TEXT_C);
    vector<int> all;
    for (int i = 0; i < totalBooks; i++) all.push_back(i);
    float tableTop = 190;
    if (screen == ADD)
    {
        inputBox(idBox, { 260, 100, 120, 40 }, "Book ID");
        inputBox(titleBox, { 395, 100, 300, 40 }, "Title");
        inputBox(authorBox, { 710, 100, 230, 40 }, "Author");
        if (button({ 955, 100, 115, 40 }, "Add", ACCENT) || enter) guiAdd();
    }
    else if (screen == VIEW)
    {
        drawText("Total Books: " + to_string(totalBooks), 260, 80, 20, TEXT_C);
        tableTop = 120;
    }
    else if (screen == SEARCH)
    {
        inputBox(queryBox, { 260, 100, 400, 40 }, searchByTitle ? "Book Title" : "Book ID");
        if (button({ 680, 100, 120, 40 }, "Search", ACCENT) || enter)
        {
            searched = !queryBox.text.empty();
            scrollRow = 0;
            if (!searched) showMessage("Input cannot be empty!", false);
            else statusText = "";
        }
        if (button({ 815, 100, 255, 40 }, searchByTitle ? "Searching by: Title" : "Searching by: ID", NAVY_BG))
        {
            searchByTitle = !searchByTitle;
            queryBox.numbersOnly = !searchByTitle;
            queryBox.text = "";
            searched = false;
        }
        vector<int> found;
        if (searched)
        {
            int id = 0;
            bool validID = parseID(queryBox.text, id);
            for (int i = 0; i < totalBooks; i++)
            {
                bool match = searchByTitle
                    ? toLowerCase(books[i].title).find(toLowerCase(queryBox.text)) != string::npos
                    : validID && books[i].id == id;
                if (match) found.push_back(i);
            }
            drawText(found.empty() ? "Book not found!" : to_string(found.size()) + " book(s) found",
                     260, 152, 20, found.empty() ? BAD : GOOD);
        }
        drawTable(found, tableTop);
    }
    else if (screen == ISSUE || screen == RETURN_BOOK)
    {
        bool issue = (screen == ISSUE);
        inputBox(idBox, { 260, 100, 200, 40 }, "Book ID (type it or click a row)");
        if (button({ 480, 100, 140, 40 }, issue ? "Issue" : "Return", ACCENT) || enter)
            guiIssueReturn(issue);
    }
    else if (screen == UPDATE)
    {
        inputBox(idBox, { 260, 100, 200, 40 }, "Book ID to update");
        bool find = button({ 480, 100, 120, 40 }, "Find", NAVY_BG);
        if (find || (enter && activeBox == &idBox)) { guiSelect(); enter = false; }
        if (selectedID != 0)
        {
            inputBox(newIdBox, { 260, 180, 120, 40 }, "New ID");
            inputBox(titleBox, { 395, 180, 300, 40 }, "New Title");
            inputBox(authorBox, { 710, 180, 230, 40 }, "New Author");
            if (button({ 955, 180, 115, 40 }, "Save", ACCENT) || enter) guiUpdate();
            tableTop = 250;
        }
    }
    else if (screen == REMOVE)
    {
        inputBox(idBox, { 260, 100, 200, 40 }, "Book ID to delete");
        if (button({ 480, 100, 120, 40 }, "Find", NAVY_BG) || enter) guiSelect();
        int i = (selectedID != 0) ? findBook(selectedID) : -1;
        if (i >= 0)
        {
            drawText(fitText("Delete \"" + books[i].title + "\" by " + books[i].author + "?", 20, 790),
                     260, 160, 20, TEXT_C);
            if (button({ 260, 195, 150, 40 }, "Yes, delete", BAD)) guiDelete();
            if (button({ 425, 195, 120, 40 }, "Cancel", NAVY_BG))
            {
                selectedID = 0;
                showMessage("Deletion cancelled.", true);
            }
            tableTop = 250;
        }
    }
    if (screen != SEARCH) drawTable(all, tableTop);
    drawText(statusText, 260, SCREEN_H - 55, 22, statusColor);
}
int runGui()
{
    InitWindow(SCREEN_W, SCREEN_H, "Library Management System");
    SetExitKey(KEY_NULL);   // stop Esc from closing the window
    SetTargetFPS(60);
    // Use a Windows font if present, otherwise raylib's own font
    const char *fontPath = "C:/Windows/Fonts/segoeui.ttf";
    bool customFont = FileExists(fontPath);
    uiFont = customFont ? LoadFontEx(fontPath, 40, nullptr, 0) : GetFontDefault();
    if (customFont) SetTextureFilter(uiFont.texture, TEXTURE_FILTER_BILINEAR);
    showMessage(to_string(totalBooks) + " book record(s) loaded.", true);
    bool quit = false;
    while (!quit && !WindowShouldClose())
    {
        handleKeyboard();
        BeginDrawing();
        ClearBackground(PAGE_BG);
        drawScreen(quit);
        EndDrawing();
    }
    saveBooks();
    if (customFont) UnloadFont(uiFont);
    CloseWindow();
    return 0;
}

int main(int argc, char *argv[])
{
    loadBooks();
    if (argc > 1 && string(argv[1]) == "--console")
        return consoleMain();
    return runGui();
}
